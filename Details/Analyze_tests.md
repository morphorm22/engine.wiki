Start testing: Nov 24 07:08 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.05e-06)

Running unit tests ...

[strallc:2223034] *** Process received signal ***
[strallc:2223034] Signal: Floating point exception (8)
[strallc:2223034] Signal code: Invalid floating point operation (7)
[strallc:2223034] Failing at address: 0x7fd8e0748120
[strallc:2223034] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd8e5a42520]
[strallc:2223034] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd8e0748120]
[strallc:2223034] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd8e06c8c1a]
[strallc:2223034] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd8e07683e3]
[strallc:2223034] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd8e0464a13]
[strallc:2223034] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd8e0520ce5]
[strallc:2223034] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd8e0af02c3]
[strallc:2223034] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd8e0af97f9]
[strallc:2223034] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd8e0a9a628]
[strallc:2223034] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd8e0a9dc2d]
[strallc:2223034] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd8e0a9dea9]
[strallc:2223034] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd8e6196d23]
[strallc:2223034] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd8e6b2048f]
[strallc:2223034] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd8e6b2fd75]
[strallc:2223034] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd8ef470da5]
[strallc:2223034] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd8ef471285]
[strallc:2223034] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x5557267f8796]
[strallc:2223034] [17] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5557267fa1ad]
[strallc:2223034] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd8ef3161cb]
[strallc:2223034] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd8ef31c183]
[strallc:2223034] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd8ef31e093]
[strallc:2223034] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd8ef31ec57]
[strallc:2223034] [22] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5557267d0b7f]
[strallc:2223034] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd8e5a29d90]
[strallc:2223034] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd8e5a29e40]
[strallc:2223034] [25] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5557267d0c75]
[strallc:2223034] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 24 07:08 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runBLASUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.36e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000141 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (5.3e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (3.21e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (1.33e-05 sec)
[strallc:2223041] *** Process received signal ***
[strallc:2223041] Signal: Floating point exception (8)
[strallc:2223041] Signal code: Invalid floating point operation (7)
[strallc:2223041] Failing at address: 0x7f1369f48120
[strallc:2223041] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1378c42520]
[strallc:2223041] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1369f48120]
[strallc:2223041] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1369ec8c1a]
[strallc:2223041] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1369f683e3]
[strallc:2223041] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1369c64a13]
[strallc:2223041] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1369d20ce5]
[strallc:2223041] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f136a2b52c3]
[strallc:2223041] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f136a2be7f9]
[strallc:2223041] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f136a25f628]
[strallc:2223041] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f136a262c2d]
[strallc:2223041] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f136a262ea9]
[strallc:2223041] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1379270d23]
[strallc:2223041] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f13797c548f]
[strallc:2223041] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f13797d4d75]
[strallc:2223041] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f137a041da5]
[strallc:2223041] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f137a042285]
[strallc:2223041] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55640e786ca8]
[strallc:2223041] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f13799e01cb]
[strallc:2223041] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f13799e6183]
[strallc:2223041] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f13799e8093]
[strallc:2223041] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f13799e8c57]
[strallc:2223041] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests(main+0x4f)[0x55640e7849af]
[strallc:2223041] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1378c29d90]
[strallc:2223041] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1378c29e40]
[strallc:2223041] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests(_start+0x25)[0x55640e784aa5]
[strallc:2223041] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.24 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Nov 24 07:08 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElectroThermalUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.65e-06)

Running unit tests ...

[strallc:2223048] *** Process received signal ***
[strallc:2223048] Signal: Floating point exception (8)
[strallc:2223048] Signal code: Invalid floating point operation (7)
[strallc:2223048] Failing at address: 0x7fabc4d48120
[strallc:2223048] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fabca042520]
[strallc:2223048] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fabc4d48120]
[strallc:2223048] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fabc4cc8c1a]
[strallc:2223048] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fabc4d683e3]
[strallc:2223048] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fabc4a64a13]
[strallc:2223048] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fabc4b20ce5]
[strallc:2223048] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fabc50f02c3]
[strallc:2223048] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fabc50f97f9]
[strallc:2223048] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fabc509a628]
[strallc:2223048] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fabc509dc2d]
[strallc:2223048] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fabc509dea9]
[strallc:2223048] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fabcb107d23]
[strallc:2223048] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fabcb18948f]
[strallc:2223048] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fabcb198d75]
[strallc:2223048] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fabd3ad1da5]
[strallc:2223048] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fabd3ad2285]
[strallc:2223048] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x561c1baa9712]
[strallc:2223048] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fabcb2b91cb]
[strallc:2223048] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fabcb2bf183]
[strallc:2223048] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fabcb2c1093]
[strallc:2223048] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fabcb2c1c57]
[strallc:2223048] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x561c1baa744f]
[strallc:2223048] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fabca029d90]
[strallc:2223048] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fabca029e40]
[strallc:2223048] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x561c1baa7545]
[strallc:2223048] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 24 07:08 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.75e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000349 sec)
[strallc:2223055] *** Process received signal ***
[strallc:2223055] Signal: Floating point exception (8)
[strallc:2223055] Signal code: Invalid floating point operation (7)
[strallc:2223055] Failing at address: 0x7fc426348120
[strallc:2223055] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc42b642520]
[strallc:2223055] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc426348120]
[strallc:2223055] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc4262c8c1a]
[strallc:2223055] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc4263683e3]
[strallc:2223055] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc426064a13]
[strallc:2223055] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc426120ce5]
[strallc:2223055] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc4266f02c3]
[strallc:2223055] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc4266f97f9]
[strallc:2223055] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc42669a628]
[strallc:2223055] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc42669dc2d]
[strallc:2223055] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc42669dea9]
[strallc:2223055] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc42bcafd23]
[strallc:2223055] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc42c75848f]
[strallc:2223055] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc42c767d75]
[strallc:2223055] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc435000da5]
[strallc:2223055] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc435001285]
[strallc:2223055] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5592e75fbd6e]
[strallc:2223055] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc42c7e01cb]
[strallc:2223055] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc42c7e6183]
[strallc:2223055] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc42c7e8093]
[strallc:2223055] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc42c7e8c57]
[strallc:2223055] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5592e75f78df]
[strallc:2223055] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc42b629d90]
[strallc:2223055] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc42b629e40]
[strallc:2223055] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5592e75f79d5]
[strallc:2223055] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 24 07:08 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.35e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000187 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000132 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.24e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.33e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.95e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.1e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.09e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.65e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.71e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000195 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.51e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.59e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.88e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.34e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.85e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.29e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.22e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.13e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.04e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.13e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.04e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.16e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)

Total Time: 0.00243 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 24 07:08 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.89e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000228 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.99e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000188 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00144 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000151 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00148 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000135 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000353 sec)

Total Time: 0.00416 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 24 07:08 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runMaterialBasisUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.3e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000568 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000196 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000176 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000192 sec)

Total Time: 0.00131 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 24 07:08 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runReadDataUnitTests" start time: Nov 24 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.79e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.65e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.18e-05 sec)
[strallc:2223083] *** Process received signal ***
[strallc:2223083] Signal: Floating point exception (8)
[strallc:2223083] Signal code: Invalid floating point operation (7)
[strallc:2223083] Failing at address: 0x7fb33b148120
[strallc:2223083] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb340442520]
[strallc:2223083] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb33b148120]
[strallc:2223083] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb33b0c8c1a]
[strallc:2223083] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb33b1683e3]
[strallc:2223083] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb33ae64a13]
[strallc:2223083] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb33af20ce5]
[strallc:2223083] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb33b4f02c3]
[strallc:2223083] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb33b4f97f9]
[strallc:2223083] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb33b49a628]
[strallc:2223083] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb33b49dc2d]
[strallc:2223083] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb33b49dea9]
[strallc:2223083] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb340b73d23]
[strallc:2223083] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb340be848f]
[strallc:2223083] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb340bf7d75]
[strallc:2223083] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb349d0dda5]
[strallc:2223083] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb349d0e285]
[strallc:2223083] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x564bc8591927]
[strallc:2223083] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb349cda1cb]
[strallc:2223083] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb349ce0183]
[strallc:2223083] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb349ce2093]
[strallc:2223083] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb349ce2c57]
[strallc:2223083] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests(main+0x4f)[0x564bc858d57f]
[strallc:2223083] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb340429d90]
[strallc:2223083] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb340429e40]
[strallc:2223083] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests(_start+0x25)[0x564bc858d675]
[strallc:2223083] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 24 07:09 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.87e-06)

Running unit tests ...

[strallc:2223090] *** Process received signal ***
[strallc:2223090] Signal: Floating point exception (8)
[strallc:2223090] Signal code: Invalid floating point operation (7)
[strallc:2223090] Failing at address: 0x7fbbd7148120
[strallc:2223090] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbbdc442520]
[strallc:2223090] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbbd7148120]
[strallc:2223090] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbbd70c8c1a]
[strallc:2223090] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbbd71683e3]
[strallc:2223090] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbbd6e64a13]
[strallc:2223090] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbbd6f20ce5]
[strallc:2223090] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbbd74f02c3]
[strallc:2223090] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbbd74f97f9]
[strallc:2223090] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbbd749a628]
[strallc:2223090] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbbd749dc2d]
[strallc:2223090] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbbd749dea9]
[strallc:2223090] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbbdd522d23]
[strallc:2223090] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbbdd5a948f]
[strallc:2223090] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbbdd5b8d75]
[strallc:2223090] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbbe5ee2da5]
[strallc:2223090] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbbe5ee3285]
[strallc:2223090] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55c640daab82]
[strallc:2223090] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbbdd6b91cb]
[strallc:2223090] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbbdd6bf183]
[strallc:2223090] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbbdd6c1093]
[strallc:2223090] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbbdd6c1c57]
[strallc:2223090] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55c640da83df]
[strallc:2223090] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbbdc429d90]
[strallc:2223090] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbbdc429e40]
[strallc:2223090] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55c640da84d5]
[strallc:2223090] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 24 07:09 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElementUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.02e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.14e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.46e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.38e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (8.94e-06 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.77e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.15e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (7.56e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (8.4e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.43e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (1.84e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (2.92e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.63e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.65e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000158 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000167 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.44e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.84e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.79e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.29e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.68e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000125 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.03e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.06e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.41e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.14e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (5.64e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.02e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.53e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (1.78e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.86e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (7.8e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.85e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (1.83e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.53e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (3.31e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (1.98e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (8.63e-06 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (2.65e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (1.94e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.26e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (1.91e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (4.98e-05 sec)
[strallc:2223097] *** Process received signal ***
[strallc:2223097] Signal: Floating point exception (8)
[strallc:2223097] Signal code: Invalid floating point operation (7)
[strallc:2223097] Failing at address: 0x7f6fbad48120
[strallc:2223097] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6fc9242520]
[strallc:2223097] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6fbad48120]
[strallc:2223097] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6fbacc8c1a]
[strallc:2223097] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6fbad683e3]
[strallc:2223097] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6fbaa64a13]
[strallc:2223097] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6fbab20ce5]
[strallc:2223097] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6fbb0f02c3]
[strallc:2223097] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6fbb0f97f9]
[strallc:2223097] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6fbb09a628]
[strallc:2223097] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6fbb09dc2d]
[strallc:2223097] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6fbb09dea9]
[strallc:2223097] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6fc9470d23]
[strallc:2223097] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6fc98e148f]
[strallc:2223097] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6fc98f0d75]
[strallc:2223097] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6fc9f96da5]
[strallc:2223097] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6fc9f97285]
[strallc:2223097] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b32ac7c9a8]
[strallc:2223097] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6fc9e3c1cb]
[strallc:2223097] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6fc9e42183]
[strallc:2223097] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6fc9e44093]
[strallc:2223097] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6fc9e44c57]
[strallc:2223097] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests(main+0x4f)[0x55b32ac52e9f]
[strallc:2223097] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6fc9229d90]
[strallc:2223097] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6fc9229e40]
[strallc:2223097] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests(_start+0x25)[0x55b32ac52f95]
[strallc:2223097] *** End of error message ***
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
"runElementUnitTests" end time: Nov 24 07:09 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.37e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000528 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000156 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.57e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.68e-05 sec)

Total Time: 0.000902 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 24 07:09 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runTensorNormUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.93e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.00043 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000169 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000135 sec)

Total Time: 0.000912 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 24 07:09 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.76e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.65e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.61e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.62e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.08e-05 sec)

Total Time: 0.000147 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 24 07:09 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runThermostaticUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.37e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000167 sec)
[strallc:2223125] *** Process received signal ***
[strallc:2223125] Signal: Floating point exception (8)
[strallc:2223125] Signal code: Invalid floating point operation (7)
[strallc:2223125] Failing at address: 0x7f3476148120
[strallc:2223125] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f347b442520]
[strallc:2223125] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3476148120]
[strallc:2223125] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f34760c8c1a]
[strallc:2223125] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f34761683e3]
[strallc:2223125] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3475e64a13]
[strallc:2223125] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3475f20ce5]
[strallc:2223125] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f34764f02c3]
[strallc:2223125] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f34764f97f9]
[strallc:2223125] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f347649a628]
[strallc:2223125] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f347649dc2d]
[strallc:2223125] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f347649dea9]
[strallc:2223125] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f347c507d23]
[strallc:2223125] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f347c58948f]
[strallc:2223125] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f347c598d75]
[strallc:2223125] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3484ec9da5]
[strallc:2223125] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3484eca285]
[strallc:2223125] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fa6047cc78]
[strallc:2223125] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f347c6b91cb]
[strallc:2223125] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f347c6bf183]
[strallc:2223125] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f347c6c1093]
[strallc:2223125] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f347c6c1c57]
[strallc:2223125] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55fa6046c1ef]
[strallc:2223125] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f347b429d90]
[strallc:2223125] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f347b429e40]
[strallc:2223125] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55fa6046c2e5]
[strallc:2223125] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 24 07:09 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElastostaticUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.62e-06)

Running unit tests ...

[strallc:2223132] *** Process received signal ***
[strallc:2223132] Signal: Floating point exception (8)
[strallc:2223132] Signal code: Invalid floating point operation (7)
[strallc:2223132] Failing at address: 0x7fa7ae348120
[strallc:2223132] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa7b3642520]
[strallc:2223132] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa7ae348120]
[strallc:2223132] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa7ae2c8c1a]
[strallc:2223132] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa7ae3683e3]
[strallc:2223132] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa7ae064a13]
[strallc:2223132] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa7ae120ce5]
[strallc:2223132] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa7ae6f02c3]
[strallc:2223132] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa7ae6f97f9]
[strallc:2223132] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa7ae69a628]
[strallc:2223132] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa7ae69dc2d]
[strallc:2223132] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa7ae69dea9]
[strallc:2223132] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa7b3d96d23]
[strallc:2223132] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa7b474048f]
[strallc:2223132] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa7b474fd75]
[strallc:2223132] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa7bd098da5]
[strallc:2223132] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa7bd099285]
[strallc:2223132] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x560050099323]
[strallc:2223132] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa7bcf3e1cb]
[strallc:2223132] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa7bcf44183]
[strallc:2223132] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa7bcf46093]
[strallc:2223132] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa7bcf46c57]
[strallc:2223132] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56005008911f]
[strallc:2223132] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa7b3629d90]
[strallc:2223132] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa7b3629e40]
[strallc:2223132] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests(_start+0x25)[0x560050089215]
[strallc:2223132] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 24 07:09 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.06e-06)

Running unit tests ...

[strallc:2223139] *** Process received signal ***
[strallc:2223139] Signal: Floating point exception (8)
[strallc:2223139] Signal code: Invalid floating point operation (7)
[strallc:2223139] Failing at address: 0x7ff6bdb48120
[strallc:2223139] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff6c2e42520]
[strallc:2223139] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff6bdb48120]
[strallc:2223139] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff6bdac8c1a]
[strallc:2223139] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff6bdb683e3]
[strallc:2223139] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff6bd864a13]
[strallc:2223139] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff6bd920ce5]
[strallc:2223139] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff6bdef02c3]
[strallc:2223139] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff6bdef97f9]
[strallc:2223139] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff6bde9a628]
[strallc:2223139] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff6bde9dc2d]
[strallc:2223139] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff6bde9dea9]
[strallc:2223139] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff6c34afd23]
[strallc:2223139] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff6c3f5848f]
[strallc:2223139] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff6c3f67d75]
[strallc:2223139] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff6cc7ecda5]
[strallc:2223139] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff6cc7ed285]
[strallc:2223139] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f2e6c77273]
[strallc:2223139] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff6c3fe01cb]
[strallc:2223139] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff6c3fe6183]
[strallc:2223139] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff6c3fe8093]
[strallc:2223139] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff6c3fe8c57]
[strallc:2223139] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55f2e6c6295f]
[strallc:2223139] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff6c2e29d90]
[strallc:2223139] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff6c2e29e40]
[strallc:2223139] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55f2e6c62a55]
[strallc:2223139] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 24 07:09 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runThermoelasticUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

[strallc:2223146] *** Process received signal ***
[strallc:2223146] Signal: Floating point exception (8)
[strallc:2223146] Signal code: Invalid floating point operation (7)
[strallc:2223146] Failing at address: 0x7fcf2a948120
[strallc:2223146] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcf2fc42520]
[strallc:2223146] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcf2a948120]
[strallc:2223146] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcf2a8c8c1a]
[strallc:2223146] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcf2a9683e3]
[strallc:2223146] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcf2a664a13]
[strallc:2223146] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcf2a720ce5]
[strallc:2223146] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcf2acf02c3]
[strallc:2223146] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcf2acf97f9]
[strallc:2223146] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcf2ac9a628]
[strallc:2223146] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcf2ac9dc2d]
[strallc:2223146] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcf2ac9dea9]
[strallc:2223146] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcf30796d23]
[strallc:2223146] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcf396a348f]
[strallc:2223146] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcf396b2d75]
[strallc:2223146] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fcf39781540]
[strallc:2223146] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x559fe0503c89]
[strallc:2223146] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcf397501cb]
[strallc:2223146] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcf39756183]
[strallc:2223146] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcf39758093]
[strallc:2223146] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcf39758c57]
[strallc:2223146] [20] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x559fe050090f]
[strallc:2223146] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcf2fc29d90]
[strallc:2223146] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcf2fc29e40]
[strallc:2223146] [23] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x559fe0500a05]
[strallc:2223146] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 24 07:09 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runAugLagStressUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (5.88e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.05e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.1e-05 sec)
[strallc:2223153] *** Process received signal ***
[strallc:2223153] Signal: Floating point exception (8)
[strallc:2223153] Signal code: Invalid floating point operation (7)
[strallc:2223153] Failing at address: 0x7ff94ef48120
[strallc:2223153] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff954842520]
[strallc:2223153] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff94ef48120]
[strallc:2223153] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff94eec8c1a]
[strallc:2223153] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff94ef683e3]
[strallc:2223153] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff94ec64a13]
[strallc:2223153] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff94ed20ce5]
[strallc:2223153] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff94f2f02c3]
[strallc:2223153] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff94f2f97f9]
[strallc:2223153] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff94f29a628]
[strallc:2223153] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff94f29dc2d]
[strallc:2223153] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff94f29dea9]
[strallc:2223153] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff955396d23]
[strallc:2223153] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff95590148f]
[strallc:2223153] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff955910d75]
[strallc:2223153] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff95e946da5]
[strallc:2223153] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff95e947285]
[strallc:2223153] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e585404138]
[strallc:2223153] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff95e9131cb]
[strallc:2223153] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff95e919183]
[strallc:2223153] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff95e91b093]
[strallc:2223153] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff95e91bc57]
[strallc:2223153] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55e5853fa79f]
[strallc:2223153] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff954829d90]
[strallc:2223153] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff954829e40]
[strallc:2223153] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55e5853fa895]
[strallc:2223153] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 24 07:09 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElectrostaticsUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

[strallc:2223160] *** Process received signal ***
[strallc:2223160] Signal: Floating point exception (8)
[strallc:2223160] Signal code: Invalid floating point operation (7)
[strallc:2223160] Failing at address: 0x7f3acad48120
[strallc:2223160] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3ad0042520]
[strallc:2223160] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3acad48120]
[strallc:2223160] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3acacc8c1a]
[strallc:2223160] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3acad683e3]
[strallc:2223160] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3acaa64a13]
[strallc:2223160] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3acab20ce5]
[strallc:2223160] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3acb0f02c3]
[strallc:2223160] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3acb0f97f9]
[strallc:2223160] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3acb09a628]
[strallc:2223160] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3acb09dc2d]
[strallc:2223160] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3acb09dea9]
[strallc:2223160] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3ad0796d23]
[strallc:2223160] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3ad116648f]
[strallc:2223160] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3ad1175d75]
[strallc:2223160] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3ad9aa0da5]
[strallc:2223160] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3ad9aa1285]
[strallc:2223160] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563bb24fe748]
[strallc:2223160] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3ad12b91cb]
[strallc:2223160] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3ad12bf183]
[strallc:2223160] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3ad12c1093]
[strallc:2223160] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3ad12c1c57]
[strallc:2223160] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x563bb24f990f]
[strallc:2223160] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3ad0029d90]
[strallc:2223160] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3ad0029e40]
[strallc:2223160] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x563bb24f9a05]
[strallc:2223160] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 24 07:09 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElectroelasticUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.11e-06)

Running unit tests ...

[strallc:2223167] *** Process received signal ***
[strallc:2223167] Signal: Floating point exception (8)
[strallc:2223167] Signal code: Invalid floating point operation (7)
[strallc:2223167] Failing at address: 0x7f5ef7748120
[strallc:2223167] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5efca42520]
[strallc:2223167] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5ef7748120]
[strallc:2223167] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5ef76c8c1a]
[strallc:2223167] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5ef77683e3]
[strallc:2223167] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5ef7464a13]
[strallc:2223167] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5ef7520ce5]
[strallc:2223167] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5ef7af02c3]
[strallc:2223167] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5ef7af97f9]
[strallc:2223167] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5ef7a9a628]
[strallc:2223167] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5ef7a9dc2d]
[strallc:2223167] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5ef7a9dea9]
[strallc:2223167] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5efdb34d23]
[strallc:2223167] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5efdba948f]
[strallc:2223167] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5efdbb8d75]
[strallc:2223167] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5f064f7da5]
[strallc:2223167] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5f064f8285]
[strallc:2223167] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x5559899a3ed3]
[strallc:2223167] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5efdcb91cb]
[strallc:2223167] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5efdcbf183]
[strallc:2223167] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5efdcc1093]
[strallc:2223167] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5efdcc1c57]
[strallc:2223167] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5559899a1f5f]
[strallc:2223167] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5efca29d90]
[strallc:2223167] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5efca29e40]
[strallc:2223167] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5559899a2055]
[strallc:2223167] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 24 07:09 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.49e-06)

Running unit tests ...

[strallc:2223174] *** Process received signal ***
[strallc:2223174] Signal: Floating point exception (8)
[strallc:2223174] Signal code: Invalid floating point operation (7)
[strallc:2223174] Failing at address: 0x7fe11c948120
[strallc:2223174] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe121c42520]
[strallc:2223174] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe11c948120]
[strallc:2223174] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe11c8c8c1a]
[strallc:2223174] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe11c9683e3]
[strallc:2223174] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe11c664a13]
[strallc:2223174] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe11c720ce5]
[strallc:2223174] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe11ccf02c3]
[strallc:2223174] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe11ccf97f9]
[strallc:2223174] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe11cc9a628]
[strallc:2223174] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe11cc9dc2d]
[strallc:2223174] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe11cc9dea9]
[strallc:2223174] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe122d34d23]
[strallc:2223174] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe122da948f]
[strallc:2223174] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe122db8d75]
[strallc:2223174] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fe12b6f7540]
[strallc:2223174] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5649ad89f562]
[strallc:2223174] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe122eb91cb]
[strallc:2223174] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe122ebf183]
[strallc:2223174] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe122ec1093]
[strallc:2223174] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe122ec1c57]
[strallc:2223174] [20] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5649ad89d84f]
[strallc:2223174] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe121c29d90]
[strallc:2223174] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe121c29e40]
[strallc:2223174] [23] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5649ad89d945]
[strallc:2223174] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 24 07:09 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.34e-06)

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
             time for copying A into supernodes:                0.001368 s
             time for numeric factorization:                    0.000088 s
             total time spent:                                  0.001455 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000069 s
             total time spent:                                  0.000079 s

TachoSolver: Release
====================
[Passed] (0.00252 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000379 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

TachoSolver: Release
====================
[Passed] (0.000351 sec)
[strallc:2223181] *** Process received signal ***
[strallc:2223181] Signal: Floating point exception (8)
[strallc:2223181] Signal code: Invalid floating point operation (7)
[strallc:2223181] Failing at address: 0x7f43e0d48120
[strallc:2223181] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f43e6242520]
[strallc:2223181] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f43e0d48120]
[strallc:2223181] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f43e0cc8c1a]
[strallc:2223181] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f43e0d683e3]
[strallc:2223181] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f43e0a64a13]
[strallc:2223181] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f43e0b20ce5]
[strallc:2223181] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f43e10f02c3]
[strallc:2223181] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f43e10f97f9]
[strallc:2223181] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f43e109a628]
[strallc:2223181] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f43e109dc2d]
[strallc:2223181] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f43e109dea9]
[strallc:2223181] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f43e6d96d23]
[strallc:2223181] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f43e733248f]
[strallc:2223181] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f43e7341d75]
[strallc:2223181] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f43f09acda5]
[strallc:2223181] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f43f09ad285]
[strallc:2223181] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55cb6432fb56]
[strallc:2223181] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f43f08ea1cb]
[strallc:2223181] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f43f08f0183]
[strallc:2223181] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f43f08f2093]
[strallc:2223181] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f43f08f2c57]
[strallc:2223181] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55cb64321fff]
[strallc:2223181] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f43e6229d90]
[strallc:2223181] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f43e6229e40]
[strallc:2223181] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55cb643220f5]
[strallc:2223181] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 24 07:09 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000269 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (7.88e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00014 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (5.85e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.29e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.96e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.79e-05 sec)
[strallc:2223188] *** Process received signal ***
[strallc:2223188] Signal: Floating point exception (8)
[strallc:2223188] Signal code: Invalid floating point operation (7)
[strallc:2223188] Failing at address: 0x7f10eb948120
[strallc:2223188] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f10f1242520]
[strallc:2223188] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f10eb948120]
[strallc:2223188] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f10eb8c8c1a]
[strallc:2223188] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f10eb9683e3]
[strallc:2223188] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f10eb664a13]
[strallc:2223188] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f10eb720ce5]
[strallc:2223188] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f10ebcf02c3]
[strallc:2223188] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f10ebcf97f9]
[strallc:2223188] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f10ebc9a628]
[strallc:2223188] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f10ebc9dc2d]
[strallc:2223188] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f10ebc9dea9]
[strallc:2223188] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f10f1d96d23]
[strallc:2223188] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f10fb29f48f]
[strallc:2223188] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f10fb2aed75]
[strallc:2223188] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f10fb37fda5]
[strallc:2223188] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f10fb380285]
[strallc:2223188] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562417a89ca8]
[strallc:2223188] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f10fb34c1cb]
[strallc:2223188] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f10fb352183]
[strallc:2223188] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f10fb354093]
[strallc:2223188] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f10fb354c57]
[strallc:2223188] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x562417a80e1f]
[strallc:2223188] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f10f1229d90]
[strallc:2223188] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f10f1229e40]
[strallc:2223188] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x562417a80f15]
[strallc:2223188] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 24 07:09 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.26e-06)

Running unit tests ...

[strallc:2223195] *** Process received signal ***
[strallc:2223195] Signal: Floating point exception (8)
[strallc:2223195] Signal code: Invalid floating point operation (7)
[strallc:2223195] Failing at address: 0x7fdfb6b48120
[strallc:2223195] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdfbc442520]
[strallc:2223195] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdfb6b48120]
[strallc:2223195] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdfb6ac8c1a]
[strallc:2223195] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdfb6b683e3]
[strallc:2223195] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdfb6864a13]
[strallc:2223195] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdfb6920ce5]
[strallc:2223195] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdfb6ef02c3]
[strallc:2223195] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdfb6ef97f9]
[strallc:2223195] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdfb6e9a628]
[strallc:2223195] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdfb6e9dc2d]
[strallc:2223195] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdfb6e9dea9]
[strallc:2223195] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdfbcf73d23]
[strallc:2223195] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdfbcfe848f]
[strallc:2223195] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdfbcff7d75]
[strallc:2223195] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdfc65bbda5]
[strallc:2223195] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdfc65bc285]
[strallc:2223195] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55be605a580f]
[strallc:2223195] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdfc64f91cb]
[strallc:2223195] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdfc64ff183]
[strallc:2223195] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdfc6501093]
[strallc:2223195] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdfc6501c57]
[strallc:2223195] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55be605a1d5f]
[strallc:2223195] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdfbc429d90]
[strallc:2223195] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdfbc429e40]
[strallc:2223195] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55be605a1e55]
[strallc:2223195] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 24 07:09 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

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
             time for copying A into supernodes:                0.008374 s
             time for numeric factorization:                    0.000090 s
             total time spent:                                  0.008464 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000068 s
             total time spent:                                  0.000078 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000012 s
             total time spent:                                  0.000026 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

TachoSolver: Release
====================
[Passed] (0.018 sec)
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
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000019 s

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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000017 s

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
[Passed] (0.0115 sec)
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
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000030 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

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
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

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
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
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
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000023 s
             total time spent:                                  0.000024 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000015 s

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
[Passed] (0.0253 sec)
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
[Passed] (0.00399 sec)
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
[Passed] (0.00397 sec)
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
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.737948e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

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
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000031 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.871707e-12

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
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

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
[Passed] (0.019 sec)

Total Time: 0.082 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.33 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 24 07:09 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.83e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (9.41e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (3.52e-05 sec)
[strallc:2223209] *** Process received signal ***
[strallc:2223209] Signal: Floating point exception (8)
[strallc:2223209] Signal code: Invalid floating point operation (7)
[strallc:2223209] Failing at address: 0x7f4269948120
[strallc:2223209] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f426ec42520]
[strallc:2223209] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4269948120]
[strallc:2223209] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f42698c8c1a]
[strallc:2223209] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f42699683e3]
[strallc:2223209] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4269664a13]
[strallc:2223209] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4269720ce5]
[strallc:2223209] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4269cf02c3]
[strallc:2223209] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4269cf97f9]
[strallc:2223209] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4269c9a628]
[strallc:2223209] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4269c9dc2d]
[strallc:2223209] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4269c9dea9]
[strallc:2223209] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f426f796d23]
[strallc:2223209] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f42786b548f]
[strallc:2223209] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f42786c4d75]
[strallc:2223209] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4278795da5]
[strallc:2223209] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4278796285]
[strallc:2223209] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5628f0cf974b]
[strallc:2223209] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f42787621cb]
[strallc:2223209] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4278768183]
[strallc:2223209] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f427876a093]
[strallc:2223209] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f427876ac57]
[strallc:2223209] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5628f0ce929f]
[strallc:2223209] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f426ec29d90]
[strallc:2223209] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f426ec29e40]
[strallc:2223209] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5628f0ce9395]
[strallc:2223209] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 24 07:09 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.05e-06)

Running unit tests ...

[strallc:2223216] *** Process received signal ***
[strallc:2223216] Signal: Floating point exception (8)
[strallc:2223216] Signal code: Invalid floating point operation (7)
[strallc:2223216] Failing at address: 0x7f0828548120
[strallc:2223216] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f082d842520]
[strallc:2223216] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0828548120]
[strallc:2223216] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f08284c8c1a]
[strallc:2223216] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f08285683e3]
[strallc:2223216] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0828264a13]
[strallc:2223216] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0828320ce5]
[strallc:2223216] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f08288f02c3]
[strallc:2223216] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f08288f97f9]
[strallc:2223216] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f082889a628]
[strallc:2223216] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f082889dc2d]
[strallc:2223216] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f082889dea9]
[strallc:2223216] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f082e922d23]
[strallc:2223216] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f082e9a948f]
[strallc:2223216] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f082e9b8d75]
[strallc:2223216] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f08372e5da5]
[strallc:2223216] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f08372e6285]
[strallc:2223216] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d382395888]
[strallc:2223216] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f082eab91cb]
[strallc:2223216] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f082eabf183]
[strallc:2223216] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f082eac1093]
[strallc:2223216] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f082eac1c57]
[strallc:2223216] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55d382377aef]
[strallc:2223216] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f082d829d90]
[strallc:2223216] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f082d829e40]
[strallc:2223216] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55d382377be5]
[strallc:2223216] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 24 07:09 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.92e-06)

Running unit tests ...

[strallc:2223223] *** Process received signal ***
[strallc:2223223] Signal: Floating point exception (8)
[strallc:2223223] Signal code: Invalid floating point operation (7)
[strallc:2223223] Failing at address: 0x7f294ad48120
[strallc:2223223] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2950642520]
[strallc:2223223] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f294ad48120]
[strallc:2223223] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f294acc8c1a]
[strallc:2223223] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f294ad683e3]
[strallc:2223223] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f294aa64a13]
[strallc:2223223] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f294ab20ce5]
[strallc:2223223] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f294b0f02c3]
[strallc:2223223] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f294b0f97f9]
[strallc:2223223] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f294b09a628]
[strallc:2223223] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f294b09dc2d]
[strallc:2223223] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f294b09dea9]
[strallc:2223223] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2951796d23]
[strallc:2223223] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2951e3948f]
[strallc:2223223] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2951e48d75]
[strallc:2223223] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f295a86dda5]
[strallc:2223223] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f295a86e285]
[strallc:2223223] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55bd1078d033]
[strallc:2223223] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f295a7131cb]
[strallc:2223223] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f295a719183]
[strallc:2223223] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f295a71b093]
[strallc:2223223] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f295a71bc57]
[strallc:2223223] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55bd10784bef]
[strallc:2223223] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2950629d90]
[strallc:2223223] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2950629e40]
[strallc:2223223] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55bd10784ce5]
[strallc:2223223] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 24 07:09 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runTachoSolverUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.55e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.4251e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.0034e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000060 s
             total time spent:                                  0.000088 s

ExternalInterface:: factorize time 0.000113491
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000053 s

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
             time for numeric solve:                            0.000002 s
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

tacho:: solve time (10) = 0.000311224
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000003 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000004 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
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
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.00024435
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

ExternalInterface:: analyze time 1.877e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.965e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000055 s

ExternalInterface:: factorize time 8.0847e-05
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
             total time spent:                                  0.000002 s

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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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

tacho:: solve time (10) = 0.00023721
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000012 s
             total time spent:                                  0.000013 s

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
             total time spent:                                  0.000003 s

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
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.000239361
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00155 sec)

Total Time: 0.00166 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 24 07:09 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runMeshMapUnitTests" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.48e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.014 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00645 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00284 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00116 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00529 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (7.26e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.32e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00354 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00349 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00336 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00122 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.0036 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00352 sec)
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
 [FAILED]  (0.00128 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00377 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.19 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.49 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[38318,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.74 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 24 07:09 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 24 07:09 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000117 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.6e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.8e-05 sec)

Total Time: 0.000638 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 24 07:09 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 24 07:09 MST
