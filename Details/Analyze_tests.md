Start testing: Nov 25 03:51 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.75e-06)

Running unit tests ...

[strallc:3807884] *** Process received signal ***
[strallc:3807884] Signal: Floating point exception (8)
[strallc:3807884] Signal code: Invalid floating point operation (7)
[strallc:3807884] Failing at address: 0x7fe04a548120
[strallc:3807884] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe04f842520]
[strallc:3807884] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe04a548120]
[strallc:3807884] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe04a4c8c1a]
[strallc:3807884] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe04a5683e3]
[strallc:3807884] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe04a264a13]
[strallc:3807884] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe04a320ce5]
[strallc:3807884] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe04a8f02c3]
[strallc:3807884] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe04a8f97f9]
[strallc:3807884] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe04a89a628]
[strallc:3807884] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe04a89dc2d]
[strallc:3807884] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe04a89dea9]
[strallc:3807884] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe050910d23]
[strallc:3807884] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe05099748f]
[strallc:3807884] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe0509a6d75]
[strallc:3807884] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe0593b9da5]
[strallc:3807884] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe0593ba285]
[strallc:3807884] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55b4e0d50796]
[strallc:3807884] [17] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55b4e0d521ad]
[strallc:3807884] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe0593861cb]
[strallc:3807884] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe05938c183]
[strallc:3807884] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe05938e093]
[strallc:3807884] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe05938ec57]
[strallc:3807884] [22] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55b4e0d28b7f]
[strallc:3807884] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe04f829d90]
[strallc:3807884] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe04f829e40]
[strallc:3807884] [25] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55b4e0d28c75]
[strallc:3807884] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 25 03:51 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runBLASUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.81e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.1e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (1.92e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.27e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (3.88e-06 sec)
[strallc:3807891] *** Process received signal ***
[strallc:3807891] Signal: Floating point exception (8)
[strallc:3807891] Signal code: Invalid floating point operation (7)
[strallc:3807891] Failing at address: 0x7f5e72148120
[strallc:3807891] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5e81042520]
[strallc:3807891] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5e72148120]
[strallc:3807891] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5e720c8c1a]
[strallc:3807891] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5e721683e3]
[strallc:3807891] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5e71e64a13]
[strallc:3807891] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5e71f20ce5]
[strallc:3807891] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5e724f02c3]
[strallc:3807891] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5e724f97f9]
[strallc:3807891] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5e7249a628]
[strallc:3807891] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5e7249dc2d]
[strallc:3807891] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5e7249dea9]
[strallc:3807891] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5e81270d23]
[strallc:3807891] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5e8170148f]
[strallc:3807891] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5e81710d75]
[strallc:3807891] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5e822c8da5]
[strallc:3807891] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5e822c9285]
[strallc:3807891] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x56426153dca8]
[strallc:3807891] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5e822951cb]
[strallc:3807891] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5e8229b183]
[strallc:3807891] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5e8229d093]
[strallc:3807891] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5e8229dc57]
[strallc:3807891] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests(main+0x4f)[0x56426153b9af]
[strallc:3807891] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5e81029d90]
[strallc:3807891] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5e81029e40]
[strallc:3807891] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BLASUnitTests(_start+0x25)[0x56426153baa5]
[strallc:3807891] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 25 03:51 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElectroThermalUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

[strallc:3807898] *** Process received signal ***
[strallc:3807898] Signal: Floating point exception (8)
[strallc:3807898] Signal code: Invalid floating point operation (7)
[strallc:3807898] Failing at address: 0x7fd874948120
[strallc:3807898] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd879c42520]
[strallc:3807898] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd874948120]
[strallc:3807898] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd8748c8c1a]
[strallc:3807898] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd8749683e3]
[strallc:3807898] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd874664a13]
[strallc:3807898] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd874720ce5]
[strallc:3807898] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd874cf02c3]
[strallc:3807898] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd874cf97f9]
[strallc:3807898] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd874c9a628]
[strallc:3807898] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd874c9dc2d]
[strallc:3807898] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd874c9dea9]
[strallc:3807898] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd87a396d23]
[strallc:3807898] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd87ad4048f]
[strallc:3807898] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd87ad4fd75]
[strallc:3807898] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd883688da5]
[strallc:3807898] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd883689285]
[strallc:3807898] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55a88593e712]
[strallc:3807898] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd88352e1cb]
[strallc:3807898] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd883534183]
[strallc:3807898] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd883536093]
[strallc:3807898] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd883536c57]
[strallc:3807898] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55a88593c44f]
[strallc:3807898] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd879c29d90]
[strallc:3807898] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd879c29e40]
[strallc:3807898] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55a88593c545]
[strallc:3807898] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 25 03:51 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000316 sec)
[strallc:3807905] *** Process received signal ***
[strallc:3807905] Signal: Floating point exception (8)
[strallc:3807905] Signal code: Invalid floating point operation (7)
[strallc:3807905] Failing at address: 0x7f2fe1148120
[strallc:3807905] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2fe6442520]
[strallc:3807905] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2fe1148120]
[strallc:3807905] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2fe10c8c1a]
[strallc:3807905] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2fe11683e3]
[strallc:3807905] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2fe0e64a13]
[strallc:3807905] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2fe0f20ce5]
[strallc:3807905] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2fe14f02c3]
[strallc:3807905] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2fe14f97f9]
[strallc:3807905] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2fe149a628]
[strallc:3807905] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2fe149dc2d]
[strallc:3807905] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2fe149dea9]
[strallc:3807905] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2fe7514d23]
[strallc:3807905] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2fe759b48f]
[strallc:3807905] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2fe75aad75]
[strallc:3807905] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2feffbbda5]
[strallc:3807905] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2feffbc285]
[strallc:3807905] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x558a1b785d6e]
[strallc:3807905] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2feff881cb]
[strallc:3807905] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2feff8e183]
[strallc:3807905] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2feff90093]
[strallc:3807905] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2feff90c57]
[strallc:3807905] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x558a1b7818df]
[strallc:3807905] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2fe6429d90]
[strallc:3807905] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2fe6429e40]
[strallc:3807905] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x558a1b7819d5]
[strallc:3807905] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 25 03:51 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000182 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000126 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.22e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (7.9e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.24e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.96e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.95e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.03e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.01e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.52e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.71e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000195 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.35e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.82e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.54e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.86e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.8e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.31e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.92e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.3e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.24e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.11e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.02e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.04e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (8.01e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.09e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)

Total Time: 0.00241 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 25 03:51 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.05e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000209 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.97e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000184 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00129 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000137 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00128 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000121 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.00032 sec)

Total Time: 0.00372 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 25 03:51 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runMaterialBasisUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.59e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000537 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000156 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000172 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000159 sec)

Total Time: 0.00119 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 25 03:51 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runReadDataUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.22e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.62e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.24e-05 sec)
[strallc:3807933] *** Process received signal ***
[strallc:3807933] Signal: Floating point exception (8)
[strallc:3807933] Signal code: Invalid floating point operation (7)
[strallc:3807933] Failing at address: 0x7f93c7348120
[strallc:3807933] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f93cc842520]
[strallc:3807933] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f93c7348120]
[strallc:3807933] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f93c72c8c1a]
[strallc:3807933] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f93c73683e3]
[strallc:3807933] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f93c7064a13]
[strallc:3807933] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f93c7120ce5]
[strallc:3807933] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f93c76f02c3]
[strallc:3807933] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f93c76f97f9]
[strallc:3807933] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f93c769a628]
[strallc:3807933] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f93c769dc2d]
[strallc:3807933] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f93c769dea9]
[strallc:3807933] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f93cceafd23]
[strallc:3807933] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f93cd97848f]
[strallc:3807933] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f93cd987d75]
[strallc:3807933] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f93d60feda5]
[strallc:3807933] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f93d60ff285]
[strallc:3807933] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x559420c8d927]
[strallc:3807933] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f93cd9e01cb]
[strallc:3807933] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f93cd9e6183]
[strallc:3807933] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f93cd9e8093]
[strallc:3807933] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f93cd9e8c57]
[strallc:3807933] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests(main+0x4f)[0x559420c8957f]
[strallc:3807933] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f93cc829d90]
[strallc:3807933] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f93cc829e40]
[strallc:3807933] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ReadDataUnitTests(_start+0x25)[0x559420c89675]
[strallc:3807933] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 25 03:51 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.13e-06)

Running unit tests ...

[strallc:3807940] *** Process received signal ***
[strallc:3807940] Signal: Floating point exception (8)
[strallc:3807940] Signal code: Invalid floating point operation (7)
[strallc:3807940] Failing at address: 0x7fd641948120
[strallc:3807940] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd646c42520]
[strallc:3807940] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd641948120]
[strallc:3807940] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd6418c8c1a]
[strallc:3807940] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd6419683e3]
[strallc:3807940] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd641664a13]
[strallc:3807940] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd641720ce5]
[strallc:3807940] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd641cf02c3]
[strallc:3807940] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd641cf97f9]
[strallc:3807940] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd641c9a628]
[strallc:3807940] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd641c9dc2d]
[strallc:3807940] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd641c9dea9]
[strallc:3807940] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd647d10d23]
[strallc:3807940] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd647d9748f]
[strallc:3807940] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd647da6d75]
[strallc:3807940] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd6507b9da5]
[strallc:3807940] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd6507ba285]
[strallc:3807940] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x556eec1eeb82]
[strallc:3807940] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd6507861cb]
[strallc:3807940] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd65078c183]
[strallc:3807940] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd65078e093]
[strallc:3807940] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd65078ec57]
[strallc:3807940] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x556eec1ec3df]
[strallc:3807940] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd646c29d90]
[strallc:3807940] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd646c29e40]
[strallc:3807940] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x556eec1ec4d5]
[strallc:3807940] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 25 03:51 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElementUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.25e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (4.04e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.88e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.77e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.01e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.18e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.38e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.46e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.01e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.06e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (1.23e-05 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.47e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.4e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.2e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000174 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000179 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.47e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.96e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.91e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.67e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.89e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000183 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.38e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.97e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.42e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.11e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.48e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.07e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.77e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.66e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.78e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.16e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.56e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.21e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.63e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.64e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.17e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.41e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.94e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.04e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.81e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.21e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.52e-05 sec)
[strallc:3807951] *** Process received signal ***
[strallc:3807951] Signal: Floating point exception (8)
[strallc:3807951] Signal code: Invalid floating point operation (7)
[strallc:3807951] Failing at address: 0x7f52a9748120
[strallc:3807951] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f52b7c42520]
[strallc:3807951] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f52a9748120]
[strallc:3807951] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f52a96c8c1a]
[strallc:3807951] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f52a97683e3]
[strallc:3807951] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f52a9464a13]
[strallc:3807951] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f52a9520ce5]
[strallc:3807951] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f52a9af02c3]
[strallc:3807951] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f52a9af97f9]
[strallc:3807951] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f52a9a9a628]
[strallc:3807951] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f52a9a9dc2d]
[strallc:3807951] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f52a9a9dea9]
[strallc:3807951] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f52b7e70d23]
[strallc:3807951] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f52b82be48f]
[strallc:3807951] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f52b82cdd75]
[strallc:3807951] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f52b896fda5]
[strallc:3807951] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f52b8970285]
[strallc:3807951] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ddacb2d9a8]
[strallc:3807951] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f52b88151cb]
[strallc:3807951] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f52b881b183]
[strallc:3807951] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f52b881d093]
[strallc:3807951] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f52b881dc57]
[strallc:3807951] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests(main+0x4f)[0x55ddacb03e9f]
[strallc:3807951] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f52b7c29d90]
[strallc:3807951] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f52b7c29e40]
[strallc:3807951] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElementUnitTests(_start+0x25)[0x55ddacb03f95]
[strallc:3807951] *** End of error message ***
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
"runElementUnitTests" end time: Nov 25 03:51 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.96e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000695 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000169 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.62e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.75e-05 sec)

Total Time: 0.00111 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 25 03:51 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runTensorNormUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.11e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000407 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000135 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.000796 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 25 03:51 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.77e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.14e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.33e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.29e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.91e-06 sec)

Total Time: 0.000114 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 25 03:51 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runThermostaticUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.85e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000194 sec)
[strallc:3807979] *** Process received signal ***
[strallc:3807979] Signal: Floating point exception (8)
[strallc:3807979] Signal code: Invalid floating point operation (7)
[strallc:3807979] Failing at address: 0x7fa6f1d48120
[strallc:3807979] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa6f7042520]
[strallc:3807979] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa6f1d48120]
[strallc:3807979] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa6f1cc8c1a]
[strallc:3807979] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa6f1d683e3]
[strallc:3807979] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa6f1a64a13]
[strallc:3807979] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa6f1b20ce5]
[strallc:3807979] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa6f20f02c3]
[strallc:3807979] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa6f20f97f9]
[strallc:3807979] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa6f209a628]
[strallc:3807979] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa6f209dc2d]
[strallc:3807979] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa6f209dea9]
[strallc:3807979] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa6f7b96d23]
[strallc:3807979] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa6f813248f]
[strallc:3807979] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa6f8141d75]
[strallc:3807979] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa700b63da5]
[strallc:3807979] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa700b64285]
[strallc:3807979] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564e17c76c78]
[strallc:3807979] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa700b301cb]
[strallc:3807979] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa700b36183]
[strallc:3807979] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa700b38093]
[strallc:3807979] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa700b38c57]
[strallc:3807979] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests(main+0x4f)[0x564e17c661ef]
[strallc:3807979] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa6f7029d90]
[strallc:3807979] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa6f7029e40]
[strallc:3807979] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermostaticUnitTests(_start+0x25)[0x564e17c662e5]
[strallc:3807979] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 25 03:51 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElastostaticUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.69e-06)

Running unit tests ...

[strallc:3807986] *** Process received signal ***
[strallc:3807986] Signal: Floating point exception (8)
[strallc:3807986] Signal code: Invalid floating point operation (7)
[strallc:3807986] Failing at address: 0x7fe1e6148120
[strallc:3807986] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe1eb442520]
[strallc:3807986] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe1e6148120]
[strallc:3807986] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe1e60c8c1a]
[strallc:3807986] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe1e61683e3]
[strallc:3807986] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe1e5e64a13]
[strallc:3807986] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe1e5f20ce5]
[strallc:3807986] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe1e64f02c3]
[strallc:3807986] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe1e64f97f9]
[strallc:3807986] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe1e649a628]
[strallc:3807986] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe1e649dc2d]
[strallc:3807986] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe1e649dea9]
[strallc:3807986] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe1ebb96d23]
[strallc:3807986] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe1ec54048f]
[strallc:3807986] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe1ec54fd75]
[strallc:3807986] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe1f4e90da5]
[strallc:3807986] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe1f4e91285]
[strallc:3807986] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x564ea012a323]
[strallc:3807986] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe1f4d361cb]
[strallc:3807986] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe1f4d3c183]
[strallc:3807986] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe1f4d3e093]
[strallc:3807986] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe1f4d3ec57]
[strallc:3807986] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests(main+0x4f)[0x564ea011a11f]
[strallc:3807986] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe1eb429d90]
[strallc:3807986] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe1eb429e40]
[strallc:3807986] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticUnitTests(_start+0x25)[0x564ea011a215]
[strallc:3807986] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 25 03:51 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.59e-06)

Running unit tests ...

[strallc:3807993] *** Process received signal ***
[strallc:3807993] Signal: Floating point exception (8)
[strallc:3807993] Signal code: Invalid floating point operation (7)
[strallc:3807993] Failing at address: 0x7f11c5d48120
[strallc:3807993] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f11cb042520]
[strallc:3807993] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f11c5d48120]
[strallc:3807993] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f11c5cc8c1a]
[strallc:3807993] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f11c5d683e3]
[strallc:3807993] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f11c5a64a13]
[strallc:3807993] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f11c5b20ce5]
[strallc:3807993] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f11c60f02c3]
[strallc:3807993] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f11c60f97f9]
[strallc:3807993] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f11c609a628]
[strallc:3807993] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f11c609dc2d]
[strallc:3807993] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f11c609dea9]
[strallc:3807993] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f11cb796d23]
[strallc:3807993] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f11cc10148f]
[strallc:3807993] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f11cc110d75]
[strallc:3807993] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f11d4a4cda5]
[strallc:3807993] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f11d4a4d285]
[strallc:3807993] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5607c7d4b273]
[strallc:3807993] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f11d48f21cb]
[strallc:3807993] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f11d48f8183]
[strallc:3807993] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f11d48fa093]
[strallc:3807993] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f11d48fac57]
[strallc:3807993] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5607c7d3695f]
[strallc:3807993] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f11cb029d90]
[strallc:3807993] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f11cb029e40]
[strallc:3807993] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5607c7d36a55]
[strallc:3807993] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 25 03:51 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runThermoelasticUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.83e-06)

Running unit tests ...

[strallc:3808000] *** Process received signal ***
[strallc:3808000] Signal: Floating point exception (8)
[strallc:3808000] Signal code: Invalid floating point operation (7)
[strallc:3808000] Failing at address: 0x7efebad48120
[strallc:3808000] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efec0042520]
[strallc:3808000] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efebad48120]
[strallc:3808000] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efebacc8c1a]
[strallc:3808000] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efebad683e3]
[strallc:3808000] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efebaa64a13]
[strallc:3808000] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efebab20ce5]
[strallc:3808000] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efebb0f02c3]
[strallc:3808000] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efebb0f97f9]
[strallc:3808000] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efebb09a628]
[strallc:3808000] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efebb09dc2d]
[strallc:3808000] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7efebb09dea9]
[strallc:3808000] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7efec1107d23]
[strallc:3808000] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efec118948f]
[strallc:3808000] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efec1198d75]
[strallc:3808000] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7efec9ad0540]
[strallc:3808000] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55a733587c89]
[strallc:3808000] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efec12b91cb]
[strallc:3808000] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efec12bf183]
[strallc:3808000] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efec12c1093]
[strallc:3808000] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efec12c1c57]
[strallc:3808000] [20] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55a73358490f]
[strallc:3808000] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efec0029d90]
[strallc:3808000] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efec0029e40]
[strallc:3808000] [23] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55a733584a05]
[strallc:3808000] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 25 03:51 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runAugLagStressUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.88e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (5.77e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.99e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.02e-05 sec)
[strallc:3808007] *** Process received signal ***
[strallc:3808007] Signal: Floating point exception (8)
[strallc:3808007] Signal code: Invalid floating point operation (7)
[strallc:3808007] Failing at address: 0x7f3529748120
[strallc:3808007] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f352f042520]
[strallc:3808007] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3529748120]
[strallc:3808007] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f35296c8c1a]
[strallc:3808007] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f35297683e3]
[strallc:3808007] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3529464a13]
[strallc:3808007] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3529520ce5]
[strallc:3808007] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3529af02c3]
[strallc:3808007] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3529af97f9]
[strallc:3808007] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3529a9a628]
[strallc:3808007] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3529a9dc2d]
[strallc:3808007] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3529a9dea9]
[strallc:3808007] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f352fb89d23]
[strallc:3808007] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f353010148f]
[strallc:3808007] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3530110d75]
[strallc:3808007] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3539137da5]
[strallc:3808007] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3539138285]
[strallc:3808007] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564e80105138]
[strallc:3808007] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f35391041cb]
[strallc:3808007] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f353910a183]
[strallc:3808007] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f353910c093]
[strallc:3808007] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f353910cc57]
[strallc:3808007] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests(main+0x4f)[0x564e800fb79f]
[strallc:3808007] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f352f029d90]
[strallc:3808007] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f352f029e40]
[strallc:3808007] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressUnitTests(_start+0x25)[0x564e800fb895]
[strallc:3808007] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 25 03:51 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElectrostaticsUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.05e-06)

Running unit tests ...

[strallc:3808014] *** Process received signal ***
[strallc:3808014] Signal: Floating point exception (8)
[strallc:3808014] Signal code: Invalid floating point operation (7)
[strallc:3808014] Failing at address: 0x7f8907b48120
[strallc:3808014] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f890ce42520]
[strallc:3808014] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8907b48120]
[strallc:3808014] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8907ac8c1a]
[strallc:3808014] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8907b683e3]
[strallc:3808014] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8907864a13]
[strallc:3808014] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8907920ce5]
[strallc:3808014] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8907ef02c3]
[strallc:3808014] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8907ef97f9]
[strallc:3808014] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8907e9a628]
[strallc:3808014] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8907e9dc2d]
[strallc:3808014] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8907e9dea9]
[strallc:3808014] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f890d596d23]
[strallc:3808014] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f890df4048f]
[strallc:3808014] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f890df4fd75]
[strallc:3808014] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f891688dda5]
[strallc:3808014] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f891688e285]
[strallc:3808014] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562dc5df3748]
[strallc:3808014] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f89167331cb]
[strallc:3808014] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8916739183]
[strallc:3808014] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f891673b093]
[strallc:3808014] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f891673bc57]
[strallc:3808014] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x562dc5dee90f]
[strallc:3808014] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f890ce29d90]
[strallc:3808014] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f890ce29e40]
[strallc:3808014] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x562dc5deea05]
[strallc:3808014] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 25 03:51 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElectroelasticUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.17e-06)

Running unit tests ...

[strallc:3808021] *** Process received signal ***
[strallc:3808021] Signal: Floating point exception (8)
[strallc:3808021] Signal code: Invalid floating point operation (7)
[strallc:3808021] Failing at address: 0x7fb391948120
[strallc:3808021] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb396c42520]
[strallc:3808021] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb391948120]
[strallc:3808021] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb3918c8c1a]
[strallc:3808021] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb3919683e3]
[strallc:3808021] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb391664a13]
[strallc:3808021] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb391720ce5]
[strallc:3808021] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb391cf02c3]
[strallc:3808021] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb391cf97f9]
[strallc:3808021] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb391c9a628]
[strallc:3808021] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb391c9dc2d]
[strallc:3808021] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb391c9dea9]
[strallc:3808021] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb3972afd23]
[strallc:3808021] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb397d3948f]
[strallc:3808021] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb397d48d75]
[strallc:3808021] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb3a05d2da5]
[strallc:3808021] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb3a05d3285]
[strallc:3808021] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55b697e65ed3]
[strallc:3808021] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb397de01cb]
[strallc:3808021] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb397de6183]
[strallc:3808021] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb397de8093]
[strallc:3808021] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb397de8c57]
[strallc:3808021] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55b697e63f5f]
[strallc:3808021] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb396c29d90]
[strallc:3808021] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb396c29e40]
[strallc:3808021] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55b697e64055]
[strallc:3808021] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 25 03:51 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.67e-06)

Running unit tests ...

[strallc:3808028] *** Process received signal ***
[strallc:3808028] Signal: Floating point exception (8)
[strallc:3808028] Signal code: Invalid floating point operation (7)
[strallc:3808028] Failing at address: 0x7f9f0c548120
[strallc:3808028] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9f11842520]
[strallc:3808028] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9f0c548120]
[strallc:3808028] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9f0c4c8c1a]
[strallc:3808028] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9f0c5683e3]
[strallc:3808028] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9f0c264a13]
[strallc:3808028] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9f0c320ce5]
[strallc:3808028] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9f0c8f02c3]
[strallc:3808028] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9f0c8f97f9]
[strallc:3808028] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9f0c89a628]
[strallc:3808028] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9f0c89dc2d]
[strallc:3808028] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9f0c89dea9]
[strallc:3808028] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9f11eafd23]
[strallc:3808028] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9f1295848f]
[strallc:3808028] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9f12967d75]
[strallc:3808028] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f9f1b1ff540]
[strallc:3808028] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55f87a3ed562]
[strallc:3808028] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9f129e01cb]
[strallc:3808028] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9f129e6183]
[strallc:3808028] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9f129e8093]
[strallc:3808028] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9f129e8c57]
[strallc:3808028] [20] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55f87a3eb84f]
[strallc:3808028] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9f11829d90]
[strallc:3808028] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9f11829e40]
[strallc:3808028] [23] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55f87a3eb945]
[strallc:3808028] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 25 03:51 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.25e-06)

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
             time for copying A into supernodes:                0.000041 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000048 s

TachoSolver: Release
====================
[Passed] (0.000779 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000239 sec)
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
[Passed] (0.000189 sec)
[strallc:3808035] *** Process received signal ***
[strallc:3808035] Signal: Floating point exception (8)
[strallc:3808035] Signal code: Invalid floating point operation (7)
[strallc:3808035] Failing at address: 0x7fb206548120
[strallc:3808035] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb20ba42520]
[strallc:3808035] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb206548120]
[strallc:3808035] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb2064c8c1a]
[strallc:3808035] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb2065683e3]
[strallc:3808035] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb206264a13]
[strallc:3808035] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb206320ce5]
[strallc:3808035] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb2068f02c3]
[strallc:3808035] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb2068f97f9]
[strallc:3808035] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb20689a628]
[strallc:3808035] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb20689dc2d]
[strallc:3808035] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb20689dea9]
[strallc:3808035] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb20c08cd23]
[strallc:3808035] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb20c10148f]
[strallc:3808035] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb20c110d75]
[strallc:3808035] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb215fc4da5]
[strallc:3808035] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb215fc5285]
[strallc:3808035] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55f2a6dfab56]
[strallc:3808035] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb20cb511cb]
[strallc:3808035] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb20cb57183]
[strallc:3808035] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb20cb59093]
[strallc:3808035] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb20cb59c57]
[strallc:3808035] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55f2a6decfff]
[strallc:3808035] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb20ba29d90]
[strallc:3808035] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb20ba29e40]
[strallc:3808035] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55f2a6ded0f5]
[strallc:3808035] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 25 03:51 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000207 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.53e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000112 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.26e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.43e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (3.32e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.06e-05 sec)
[strallc:3808042] *** Process received signal ***
[strallc:3808042] Signal: Floating point exception (8)
[strallc:3808042] Signal code: Invalid floating point operation (7)
[strallc:3808042] Failing at address: 0x7fd7ba948120
[strallc:3808042] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd7c0242520]
[strallc:3808042] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd7ba948120]
[strallc:3808042] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd7ba8c8c1a]
[strallc:3808042] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd7ba9683e3]
[strallc:3808042] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd7ba664a13]
[strallc:3808042] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd7ba720ce5]
[strallc:3808042] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd7bacf02c3]
[strallc:3808042] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd7bacf97f9]
[strallc:3808042] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd7bac9a628]
[strallc:3808042] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd7bac9dc2d]
[strallc:3808042] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd7bac9dea9]
[strallc:3808042] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd7c0d96d23]
[strallc:3808042] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd7c1a1948f]
[strallc:3808042] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd7c1a28d75]
[strallc:3808042] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd7ca35dda5]
[strallc:3808042] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd7ca35e285]
[strallc:3808042] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a5a8355ca8]
[strallc:3808042] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd7ca32a1cb]
[strallc:3808042] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd7ca330183]
[strallc:3808042] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd7ca332093]
[strallc:3808042] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd7ca332c57]
[strallc:3808042] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55a5a834ce1f]
[strallc:3808042] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd7c0229d90]
[strallc:3808042] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd7c0229e40]
[strallc:3808042] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55a5a834cf15]
[strallc:3808042] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 25 03:51 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.48e-06)

Running unit tests ...

[strallc:3808049] *** Process received signal ***
[strallc:3808049] Signal: Floating point exception (8)
[strallc:3808049] Signal code: Invalid floating point operation (7)
[strallc:3808049] Failing at address: 0x7f95e3348120
[strallc:3808049] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f95e8c42520]
[strallc:3808049] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f95e3348120]
[strallc:3808049] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f95e32c8c1a]
[strallc:3808049] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f95e33683e3]
[strallc:3808049] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f95e3064a13]
[strallc:3808049] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f95e3120ce5]
[strallc:3808049] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95e36f02c3]
[strallc:3808049] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95e36f97f9]
[strallc:3808049] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f95e369a628]
[strallc:3808049] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f95e369dc2d]
[strallc:3808049] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f95e369dea9]
[strallc:3808049] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f95e9773d23]
[strallc:3808049] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f95e97e848f]
[strallc:3808049] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f95e97f7d75]
[strallc:3808049] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f95f2db3da5]
[strallc:3808049] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f95f2db4285]
[strallc:3808049] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55ad6633c80f]
[strallc:3808049] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f95f2cf11cb]
[strallc:3808049] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f95f2cf7183]
[strallc:3808049] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f95f2cf9093]
[strallc:3808049] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f95f2cf9c57]
[strallc:3808049] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55ad66338d5f]
[strallc:3808049] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f95e8c29d90]
[strallc:3808049] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f95e8c29e40]
[strallc:3808049] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55ad66338e55]
[strallc:3808049] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 25 03:51 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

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
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000092 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000040 s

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
[Passed] (0.00652 sec)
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
[Passed] (0.00407 sec)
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
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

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
             total time spent:                                  0.000032 s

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
[Passed] (0.0252 sec)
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
[Passed] (0.0039 sec)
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
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00392 sec)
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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000007 s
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
             total time spent:                                  0.000008 s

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
             time for numeric solve:                            0.000007 s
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
             time for numeric solve:                            0.000007 s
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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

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
[Passed] (0.0188 sec)

Total Time: 0.0625 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 25 03:51 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.66e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.94e-05 sec)
[strallc:3808064] *** Process received signal ***
[strallc:3808064] Signal: Floating point exception (8)
[strallc:3808064] Signal code: Invalid floating point operation (7)
[strallc:3808064] Failing at address: 0x7ff4b1f48120
[strallc:3808064] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff4b7242520]
[strallc:3808064] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff4b1f48120]
[strallc:3808064] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff4b1ec8c1a]
[strallc:3808064] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff4b1f683e3]
[strallc:3808064] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff4b1c64a13]
[strallc:3808064] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff4b1d20ce5]
[strallc:3808064] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff4b22f02c3]
[strallc:3808064] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff4b22f97f9]
[strallc:3808064] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff4b229a628]
[strallc:3808064] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff4b229dc2d]
[strallc:3808064] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff4b229dea9]
[strallc:3808064] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff4b78afd23]
[strallc:3808064] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff4b837848f]
[strallc:3808064] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff4b8387d75]
[strallc:3808064] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff4c0c0cda5]
[strallc:3808064] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff4c0c0d285]
[strallc:3808064] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5585c67d674b]
[strallc:3808064] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff4b83e01cb]
[strallc:3808064] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff4b83e6183]
[strallc:3808064] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff4b83e8093]
[strallc:3808064] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff4b83e8c57]
[strallc:3808064] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5585c67c629f]
[strallc:3808064] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff4b7229d90]
[strallc:3808064] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff4b7229e40]
[strallc:3808064] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5585c67c6395]
[strallc:3808064] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 25 03:51 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 25 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.01e-06)

Running unit tests ...

[strallc:3808071] *** Process received signal ***
[strallc:3808071] Signal: Floating point exception (8)
[strallc:3808071] Signal code: Invalid floating point operation (7)
[strallc:3808071] Failing at address: 0x7fb3b3348120
[strallc:3808071] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb3b8642520]
[strallc:3808071] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb3b3348120]
[strallc:3808071] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb3b32c8c1a]
[strallc:3808071] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb3b33683e3]
[strallc:3808071] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb3b3064a13]
[strallc:3808071] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb3b3120ce5]
[strallc:3808071] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb3b36f02c3]
[strallc:3808071] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb3b36f97f9]
[strallc:3808071] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb3b369a628]
[strallc:3808071] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb3b369dc2d]
[strallc:3808071] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb3b369dea9]
[strallc:3808071] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb3b8d96d23]
[strallc:3808071] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb3b974048f]
[strallc:3808071] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb3b974fd75]
[strallc:3808071] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb3c2098da5]
[strallc:3808071] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb3c2099285]
[strallc:3808071] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56506ae78888]
[strallc:3808071] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb3c1f3e1cb]
[strallc:3808071] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb3c1f44183]
[strallc:3808071] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb3c1f46093]
[strallc:3808071] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb3c1f46c57]
[strallc:3808071] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x56506ae5aaef]
[strallc:3808071] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb3b8629d90]
[strallc:3808071] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb3b8629e40]
[strallc:3808071] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x56506ae5abe5]
[strallc:3808071] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 25 03:52 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 25 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.02e-06)

Running unit tests ...

[strallc:3808078] *** Process received signal ***
[strallc:3808078] Signal: Floating point exception (8)
[strallc:3808078] Signal code: Invalid floating point operation (7)
[strallc:3808078] Failing at address: 0x7f425b748120
[strallc:3808078] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4261042520]
[strallc:3808078] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f425b748120]
[strallc:3808078] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f425b6c8c1a]
[strallc:3808078] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f425b7683e3]
[strallc:3808078] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f425b464a13]
[strallc:3808078] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f425b520ce5]
[strallc:3808078] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f425baf02c3]
[strallc:3808078] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f425baf97f9]
[strallc:3808078] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f425ba9a628]
[strallc:3808078] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f425ba9dc2d]
[strallc:3808078] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f425ba9dea9]
[strallc:3808078] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4261796d23]
[strallc:3808078] [12] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f426214048f]
[strallc:3808078] [13] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f426214fd75]
[strallc:3808078] [14] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f426b0b0da5]
[strallc:3808078] [15] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f426b0b1285]
[strallc:3808078] [16] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5595ca1da033]
[strallc:3808078] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f42628b91cb]
[strallc:3808078] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f42628bf183]
[strallc:3808078] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f42628c1093]
[strallc:3808078] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7t6rk23hce7nnuyml5a7fkacumqmcbyn/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f42628c1c57]
[strallc:3808078] [21] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5595ca1d1bef]
[strallc:3808078] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4261029d90]
[strallc:3808078] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4261029e40]
[strallc:3808078] [24] /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5595ca1d1ce5]
[strallc:3808078] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 25 03:52 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runTachoSolverUnitTests" start time: Nov 25 03:52 MST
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

ExternalInterface:: analyze time 2.5928e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.904e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000072 s

ExternalInterface:: factorize time 8.8791e-05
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

tacho:: solve time (10) = 0.000220101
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

tacho:: solve time (10) = 0.000151193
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

ExternalInterface:: analyze time 1.0053e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 5.072e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000045 s

ExternalInterface:: factorize time 5.8097e-05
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

tacho:: solve time (10) = 0.000162581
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

tacho:: solve time (10) = 0.000156901
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00107 sec)

Total Time: 0.00115 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 25 03:52 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests
"runMeshMapUnitTests" start time: Nov 25 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.85e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0147 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0068 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00113 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.0053 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.86e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (4.49e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00359 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00335 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00326 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00122 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00357 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00347 sec)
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
 [FAILED]  (0.00129 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00374 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.21 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.51 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[25196,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.77 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 25 03:52 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-to4c4ma/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 25 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000118 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.7e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000645 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 25 03:52 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 25 03:52 MST
