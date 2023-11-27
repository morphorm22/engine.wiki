Start testing: Nov 27 03:50 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 27 03:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.78e-06)

Running unit tests ...

[strallc:3047079] *** Process received signal ***
[strallc:3047079] Signal: Floating point exception (8)
[strallc:3047079] Signal code: Invalid floating point operation (7)
[strallc:3047079] Failing at address: 0x7fddca748120
[strallc:3047079] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fddcfa42520]
[strallc:3047079] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fddca748120]
[strallc:3047079] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fddca6c8c1a]
[strallc:3047079] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fddca7683e3]
[strallc:3047079] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fddca464a13]
[strallc:3047079] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fddca520ce5]
[strallc:3047079] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fddcaaf02c3]
[strallc:3047079] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fddcaaf97f9]
[strallc:3047079] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fddcaa9a628]
[strallc:3047079] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fddcaa9dc2d]
[strallc:3047079] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fddcaa9dea9]
[strallc:3047079] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fddd0b19d23]
[strallc:3047079] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fddd0b9b48f]
[strallc:3047079] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fddd0baad75]
[strallc:3047079] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fddd95c0da5]
[strallc:3047079] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fddd95c1285]
[strallc:3047079] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55b387672796]
[strallc:3047079] [17] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55b3876741ad]
[strallc:3047079] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fddd958d1cb]
[strallc:3047079] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fddd9593183]
[strallc:3047079] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fddd9595093]
[strallc:3047079] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fddd9595c57]
[strallc:3047079] [22] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55b38764ab7f]
[strallc:3047079] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fddcfa29d90]
[strallc:3047079] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fddcfa29e40]
[strallc:3047079] [25] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55b38764ac75]
[strallc:3047079] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 27 03:50 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runBLASUnitTests" start time: Nov 27 03:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.32e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (6.17e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.45e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.58e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.03e-06 sec)
[strallc:3047086] *** Process received signal ***
[strallc:3047086] Signal: Floating point exception (8)
[strallc:3047086] Signal code: Invalid floating point operation (7)
[strallc:3047086] Failing at address: 0x7fada0348120
[strallc:3047086] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fadaf042520]
[strallc:3047086] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fada0348120]
[strallc:3047086] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fada02c8c1a]
[strallc:3047086] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fada03683e3]
[strallc:3047086] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fada0064a13]
[strallc:3047086] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fada0120ce5]
[strallc:3047086] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fada06b52c3]
[strallc:3047086] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fada06be7f9]
[strallc:3047086] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fada065f628]
[strallc:3047086] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fada0662c2d]
[strallc:3047086] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fada0662ea9]
[strallc:3047086] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fadaf64ed23]
[strallc:3047086] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fadb023448f]
[strallc:3047086] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fadb0243d75]
[strallc:3047086] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fadb0314da5]
[strallc:3047086] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fadb0315285]
[strallc:3047086] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5638edc93ca8]
[strallc:3047086] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fadb02e11cb]
[strallc:3047086] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fadb02e7183]
[strallc:3047086] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fadb02e9093]
[strallc:3047086] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fadb02e9c57]
[strallc:3047086] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BLASUnitTests(main+0x4f)[0x5638edc919af]
[strallc:3047086] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fadaf029d90]
[strallc:3047086] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fadaf029e40]
[strallc:3047086] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BLASUnitTests(_start+0x25)[0x5638edc91aa5]
[strallc:3047086] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 27 03:50 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runElectroThermalUnitTests" start time: Nov 27 03:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.61e-06)

Running unit tests ...

[strallc:3047093] *** Process received signal ***
[strallc:3047093] Signal: Floating point exception (8)
[strallc:3047093] Signal code: Invalid floating point operation (7)
[strallc:3047093] Failing at address: 0x7fdd60548120
[strallc:3047093] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdd65842520]
[strallc:3047093] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdd60548120]
[strallc:3047093] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdd604c8c1a]
[strallc:3047093] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdd605683e3]
[strallc:3047093] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdd60264a13]
[strallc:3047093] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdd60320ce5]
[strallc:3047093] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdd608f02c3]
[strallc:3047093] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdd608f97f9]
[strallc:3047093] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdd6089a628]
[strallc:3047093] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdd6089dc2d]
[strallc:3047093] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdd6089dea9]
[strallc:3047093] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdd66396d23]
[strallc:3047093] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdd6f2ce48f]
[strallc:3047093] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdd6f2ddd75]
[strallc:3047093] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdd6f3aeda5]
[strallc:3047093] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdd6f3af285]
[strallc:3047093] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5622949b8712]
[strallc:3047093] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdd6f37b1cb]
[strallc:3047093] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdd6f381183]
[strallc:3047093] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdd6f383093]
[strallc:3047093] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdd6f383c57]
[strallc:3047093] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5622949b644f]
[strallc:3047093] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdd65829d90]
[strallc:3047093] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdd65829e40]
[strallc:3047093] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5622949b6545]
[strallc:3047093] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 27 03:51 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.38e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000342 sec)
[strallc:3047100] *** Process received signal ***
[strallc:3047100] Signal: Floating point exception (8)
[strallc:3047100] Signal code: Invalid floating point operation (7)
[strallc:3047100] Failing at address: 0x7f0ae8748120
[strallc:3047100] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0aeda42520]
[strallc:3047100] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0ae8748120]
[strallc:3047100] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0ae86c8c1a]
[strallc:3047100] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0ae87683e3]
[strallc:3047100] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0ae8464a13]
[strallc:3047100] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0ae8520ce5]
[strallc:3047100] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0ae8af02c3]
[strallc:3047100] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0ae8af97f9]
[strallc:3047100] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0ae8a9a628]
[strallc:3047100] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0ae8a9dc2d]
[strallc:3047100] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0ae8a9dea9]
[strallc:3047100] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0aee0afd23]
[strallc:3047100] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0aeeb3948f]
[strallc:3047100] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0aeeb48d75]
[strallc:3047100] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0af73e1da5]
[strallc:3047100] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0af73e2285]
[strallc:3047100] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55ad4b1bad6e]
[strallc:3047100] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0aeebe01cb]
[strallc:3047100] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0aeebe6183]
[strallc:3047100] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0aeebe8093]
[strallc:3047100] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0aeebe8c57]
[strallc:3047100] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55ad4b1b68df]
[strallc:3047100] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0aeda29d90]
[strallc:3047100] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0aeda29e40]
[strallc:3047100] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55ad4b1b69d5]
[strallc:3047100] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 27 03:51 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.04e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.0002 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000123 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.23e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.17e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.26e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.05e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.1e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.07e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.51e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.87e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.0002 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.5e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.94e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.62e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.95e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.38e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (7e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.43e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.29e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.13e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.13e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.08e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.14e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.07e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.14e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)

Total Time: 0.00245 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 27 03:51 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.56e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000197 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.62e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000144 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00109 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000114 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00112 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000117 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000309 sec)

Total Time: 0.00324 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 27 03:51 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runMaterialBasisUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.77e-06)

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

[Passed] (0.000156 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000141 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000152 sec)

Total Time: 0.00106 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 27 03:51 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runReadDataUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.86e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.7e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (6.14e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.55e-05 sec)
[strallc:3047128] *** Process received signal ***
[strallc:3047128] Signal: Floating point exception (8)
[strallc:3047128] Signal code: Invalid floating point operation (7)
[strallc:3047128] Failing at address: 0x7f3606948120
[strallc:3047128] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f360bc42520]
[strallc:3047128] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3606948120]
[strallc:3047128] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f36068c8c1a]
[strallc:3047128] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f36069683e3]
[strallc:3047128] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3606664a13]
[strallc:3047128] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3606720ce5]
[strallc:3047128] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3606cf02c3]
[strallc:3047128] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3606cf97f9]
[strallc:3047128] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3606c9a628]
[strallc:3047128] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3606c9dc2d]
[strallc:3047128] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3606c9dea9]
[strallc:3047128] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f360c761d23]
[strallc:3047128] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f360c7e848f]
[strallc:3047128] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f360c7f7d75]
[strallc:3047128] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f36155d7da5]
[strallc:3047128] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f36155d8285]
[strallc:3047128] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x563dbf1ef927]
[strallc:3047128] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f36155a41cb]
[strallc:3047128] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f36155aa183]
[strallc:3047128] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f36155ac093]
[strallc:3047128] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f36155acc57]
[strallc:3047128] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ReadDataUnitTests(main+0x4f)[0x563dbf1eb57f]
[strallc:3047128] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f360bc29d90]
[strallc:3047128] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f360bc29e40]
[strallc:3047128] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ReadDataUnitTests(_start+0x25)[0x563dbf1eb675]
[strallc:3047128] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 27 03:51 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.68e-06)

Running unit tests ...

[strallc:3047135] *** Process received signal ***
[strallc:3047135] Signal: Floating point exception (8)
[strallc:3047135] Signal code: Invalid floating point operation (7)
[strallc:3047135] Failing at address: 0x7f7c17748120
[strallc:3047135] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7c1ca42520]
[strallc:3047135] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7c17748120]
[strallc:3047135] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7c176c8c1a]
[strallc:3047135] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7c177683e3]
[strallc:3047135] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7c17464a13]
[strallc:3047135] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7c17520ce5]
[strallc:3047135] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7c17af02c3]
[strallc:3047135] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7c17af97f9]
[strallc:3047135] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7c17a9a628]
[strallc:3047135] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7c17a9dc2d]
[strallc:3047135] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7c17a9dea9]
[strallc:3047135] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7c1d596d23]
[strallc:3047135] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7c1db3248f]
[strallc:3047135] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7c1db41d75]
[strallc:3047135] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7c26568da5]
[strallc:3047135] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7c26569285]
[strallc:3047135] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55dab3cb0b82]
[strallc:3047135] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7c265351cb]
[strallc:3047135] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7c2653b183]
[strallc:3047135] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7c2653d093]
[strallc:3047135] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7c2653dc57]
[strallc:3047135] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55dab3cae3df]
[strallc:3047135] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7c1ca29d90]
[strallc:3047135] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7c1ca29e40]
[strallc:3047135] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55dab3cae4d5]
[strallc:3047135] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 27 03:51 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runElementUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.79e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (5.02e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (4.3e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.34e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.4e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (3.41e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.37e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (1.08e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.42e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (4.09e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (3.44e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.98e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.05e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (7.71e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000228 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000251 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2.26e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.17e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.63e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (5.54e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.05e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000185 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.61e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.03e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (4e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.29e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.73e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.37e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (8.15e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.82e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.74e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.19e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.07e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.22e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.7e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.91e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.3e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.49e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.41e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.43e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.99e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.31e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.83e-05 sec)
[strallc:3047142] *** Process received signal ***
[strallc:3047142] Signal: Floating point exception (8)
[strallc:3047142] Signal code: Invalid floating point operation (7)
[strallc:3047142] Failing at address: 0x7fc659148120
[strallc:3047142] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc667642520]
[strallc:3047142] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc659148120]
[strallc:3047142] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc6590c8c1a]
[strallc:3047142] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc6591683e3]
[strallc:3047142] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc658e64a13]
[strallc:3047142] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc658f20ce5]
[strallc:3047142] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc6594f02c3]
[strallc:3047142] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc6594f97f9]
[strallc:3047142] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc65949a628]
[strallc:3047142] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc65949dc2d]
[strallc:3047142] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc65949dea9]
[strallc:3047142] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc667870d23]
[strallc:3047142] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc667d0148f]
[strallc:3047142] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc667d10d75]
[strallc:3047142] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc6683cbda5]
[strallc:3047142] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc6683cc285]
[strallc:3047142] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557caf2ac9a8]
[strallc:3047142] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc6682711cb]
[strallc:3047142] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc668277183]
[strallc:3047142] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc668279093]
[strallc:3047142] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc668279c57]
[strallc:3047142] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElementUnitTests(main+0x4f)[0x557caf282e9f]
[strallc:3047142] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc667629d90]
[strallc:3047142] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc667629e40]
[strallc:3047142] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElementUnitTests(_start+0x25)[0x557caf282f95]
[strallc:3047142] *** End of error message ***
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
"runElementUnitTests" end time: Nov 27 03:51 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.05e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000404 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (9.64e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (3.78e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.01e-05 sec)

Total Time: 0.000654 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 27 03:51 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runTensorNormUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.47e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000389 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000136 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000107 sec)

Total Time: 0.000779 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 27 03:51 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.31e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.62e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.85e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.55e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.86e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.04e-05 sec)

Total Time: 0.000136 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 27 03:51 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runThermostaticUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000219 sec)
[strallc:3047170] *** Process received signal ***
[strallc:3047170] Signal: Floating point exception (8)
[strallc:3047170] Signal code: Invalid floating point operation (7)
[strallc:3047170] Failing at address: 0x7ff462948120
[strallc:3047170] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff467c42520]
[strallc:3047170] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff462948120]
[strallc:3047170] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff4628c8c1a]
[strallc:3047170] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff4629683e3]
[strallc:3047170] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff462664a13]
[strallc:3047170] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff462720ce5]
[strallc:3047170] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff462cf02c3]
[strallc:3047170] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff462cf97f9]
[strallc:3047170] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff462c9a628]
[strallc:3047170] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff462c9dc2d]
[strallc:3047170] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff462c9dea9]
[strallc:3047170] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff468d34d23]
[strallc:3047170] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff468da948f]
[strallc:3047170] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff468db8d75]
[strallc:3047170] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff4716f6da5]
[strallc:3047170] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff4716f7285]
[strallc:3047170] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5652dcfe7c78]
[strallc:3047170] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff468eb91cb]
[strallc:3047170] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff468ebf183]
[strallc:3047170] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff468ec1093]
[strallc:3047170] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff468ec1c57]
[strallc:3047170] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5652dcfd71ef]
[strallc:3047170] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff467c29d90]
[strallc:3047170] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff467c29e40]
[strallc:3047170] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5652dcfd72e5]
[strallc:3047170] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 27 03:51 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runElastostaticUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.3e-06)

Running unit tests ...

[strallc:3047177] *** Process received signal ***
[strallc:3047177] Signal: Floating point exception (8)
[strallc:3047177] Signal code: Invalid floating point operation (7)
[strallc:3047177] Failing at address: 0x7f6688748120
[strallc:3047177] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f668da42520]
[strallc:3047177] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6688748120]
[strallc:3047177] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f66886c8c1a]
[strallc:3047177] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f66887683e3]
[strallc:3047177] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6688464a13]
[strallc:3047177] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6688520ce5]
[strallc:3047177] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6688af02c3]
[strallc:3047177] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6688af97f9]
[strallc:3047177] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6688a9a628]
[strallc:3047177] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6688a9dc2d]
[strallc:3047177] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6688a9dea9]
[strallc:3047177] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f668e0afd23]
[strallc:3047177] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f668eb5848f]
[strallc:3047177] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f668eb67d75]
[strallc:3047177] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f66973f8da5]
[strallc:3047177] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f66973f9285]
[strallc:3047177] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55782ecc7323]
[strallc:3047177] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f668ebe01cb]
[strallc:3047177] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f668ebe6183]
[strallc:3047177] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f668ebe8093]
[strallc:3047177] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f668ebe8c57]
[strallc:3047177] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55782ecb711f]
[strallc:3047177] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f668da29d90]
[strallc:3047177] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f668da29e40]
[strallc:3047177] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55782ecb7215]
[strallc:3047177] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 27 03:51 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

[strallc:3047184] *** Process received signal ***
[strallc:3047184] Signal: Floating point exception (8)
[strallc:3047184] Signal code: Invalid floating point operation (7)
[strallc:3047184] Failing at address: 0x7f926df48120
[strallc:3047184] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9273242520]
[strallc:3047184] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f926df48120]
[strallc:3047184] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f926dec8c1a]
[strallc:3047184] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f926df683e3]
[strallc:3047184] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f926dc64a13]
[strallc:3047184] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f926dd20ce5]
[strallc:3047184] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f926e2f02c3]
[strallc:3047184] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f926e2f97f9]
[strallc:3047184] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f926e29a628]
[strallc:3047184] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f926e29dc2d]
[strallc:3047184] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f926e29dea9]
[strallc:3047184] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f92738afd23]
[strallc:3047184] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f927433948f]
[strallc:3047184] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9274348d75]
[strallc:3047184] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f927cbdeda5]
[strallc:3047184] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f927cbdf285]
[strallc:3047184] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x561f4556c273]
[strallc:3047184] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f92743e01cb]
[strallc:3047184] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f92743e6183]
[strallc:3047184] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f92743e8093]
[strallc:3047184] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f92743e8c57]
[strallc:3047184] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x561f4555795f]
[strallc:3047184] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9273229d90]
[strallc:3047184] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9273229e40]
[strallc:3047184] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x561f45557a55]
[strallc:3047184] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 27 03:51 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runThermoelasticUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.41e-06)

Running unit tests ...

[strallc:3047191] *** Process received signal ***
[strallc:3047191] Signal: Floating point exception (8)
[strallc:3047191] Signal code: Invalid floating point operation (7)
[strallc:3047191] Failing at address: 0x7f6414148120
[strallc:3047191] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6419442520]
[strallc:3047191] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6414148120]
[strallc:3047191] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f64140c8c1a]
[strallc:3047191] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f64141683e3]
[strallc:3047191] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6413e64a13]
[strallc:3047191] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6413f20ce5]
[strallc:3047191] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f64144f02c3]
[strallc:3047191] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f64144f97f9]
[strallc:3047191] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f641449a628]
[strallc:3047191] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f641449dc2d]
[strallc:3047191] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f641449dea9]
[strallc:3047191] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f641a534d23]
[strallc:3047191] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f641a5a948f]
[strallc:3047191] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f641a5b8d75]
[strallc:3047191] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f6422efe540]
[strallc:3047191] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x564f9aa34c89]
[strallc:3047191] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f641a6b91cb]
[strallc:3047191] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f641a6bf183]
[strallc:3047191] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f641a6c1093]
[strallc:3047191] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f641a6c1c57]
[strallc:3047191] [20] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x564f9aa3190f]
[strallc:3047191] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6419429d90]
[strallc:3047191] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6419429e40]
[strallc:3047191] [23] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x564f9aa31a05]
[strallc:3047191] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 27 03:51 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runAugLagStressUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.68e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (6.04e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.08e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.21e-05 sec)
[strallc:3047198] *** Process received signal ***
[strallc:3047198] Signal: Floating point exception (8)
[strallc:3047198] Signal code: Invalid floating point operation (7)
[strallc:3047198] Failing at address: 0x7f2ac1948120
[strallc:3047198] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2ac7242520]
[strallc:3047198] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2ac1948120]
[strallc:3047198] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2ac18c8c1a]
[strallc:3047198] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2ac19683e3]
[strallc:3047198] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2ac1664a13]
[strallc:3047198] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2ac1720ce5]
[strallc:3047198] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2ac1cf02c3]
[strallc:3047198] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2ac1cf97f9]
[strallc:3047198] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2ac1c9a628]
[strallc:3047198] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2ac1c9dc2d]
[strallc:3047198] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2ac1c9dea9]
[strallc:3047198] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2ac8396d23]
[strallc:3047198] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2ac8a5948f]
[strallc:3047198] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2ac8a68d75]
[strallc:3047198] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2ad1491da5]
[strallc:3047198] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2ad1492285]
[strallc:3047198] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5558ba164138]
[strallc:3047198] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2ad13371cb]
[strallc:3047198] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2ad133d183]
[strallc:3047198] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2ad133f093]
[strallc:3047198] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2ad133fc57]
[strallc:3047198] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressUnitTests(main+0x4f)[0x5558ba15a79f]
[strallc:3047198] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2ac7229d90]
[strallc:3047198] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2ac7229e40]
[strallc:3047198] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressUnitTests(_start+0x25)[0x5558ba15a895]
[strallc:3047198] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 27 03:51 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runElectrostaticsUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.4e-06)

Running unit tests ...

[strallc:3047205] *** Process received signal ***
[strallc:3047205] Signal: Floating point exception (8)
[strallc:3047205] Signal code: Invalid floating point operation (7)
[strallc:3047205] Failing at address: 0x7fec78148120
[strallc:3047205] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fec7d442520]
[strallc:3047205] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fec78148120]
[strallc:3047205] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fec780c8c1a]
[strallc:3047205] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fec781683e3]
[strallc:3047205] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fec77e64a13]
[strallc:3047205] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fec77f20ce5]
[strallc:3047205] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fec784f02c3]
[strallc:3047205] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fec784f97f9]
[strallc:3047205] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fec7849a628]
[strallc:3047205] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fec7849dc2d]
[strallc:3047205] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fec7849dea9]
[strallc:3047205] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fec7daafd23]
[strallc:3047205] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fec7e57448f]
[strallc:3047205] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fec7e583d75]
[strallc:3047205] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fec86e06da5]
[strallc:3047205] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fec86e07285]
[strallc:3047205] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557cd938d748]
[strallc:3047205] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fec7e5e01cb]
[strallc:3047205] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fec7e5e6183]
[strallc:3047205] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fec7e5e8093]
[strallc:3047205] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fec7e5e8c57]
[strallc:3047205] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x557cd938890f]
[strallc:3047205] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fec7d429d90]
[strallc:3047205] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fec7d429e40]
[strallc:3047205] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x557cd9388a05]
[strallc:3047205] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 27 03:51 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runElectroelasticUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.41e-06)

Running unit tests ...

[strallc:3047212] *** Process received signal ***
[strallc:3047212] Signal: Floating point exception (8)
[strallc:3047212] Signal code: Invalid floating point operation (7)
[strallc:3047212] Failing at address: 0x7f11ba948120
[strallc:3047212] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f11bfc42520]
[strallc:3047212] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f11ba948120]
[strallc:3047212] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f11ba8c8c1a]
[strallc:3047212] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f11ba9683e3]
[strallc:3047212] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f11ba664a13]
[strallc:3047212] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f11ba720ce5]
[strallc:3047212] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f11bacf02c3]
[strallc:3047212] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f11bacf97f9]
[strallc:3047212] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f11bac9a628]
[strallc:3047212] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f11bac9dc2d]
[strallc:3047212] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f11bac9dea9]
[strallc:3047212] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f11c0796d23]
[strallc:3047212] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f11c0d3248f]
[strallc:3047212] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f11c0d41d75]
[strallc:3047212] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f11c9762da5]
[strallc:3047212] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f11c9763285]
[strallc:3047212] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x558232c58ed3]
[strallc:3047212] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f11c972f1cb]
[strallc:3047212] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f11c9735183]
[strallc:3047212] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f11c9737093]
[strallc:3047212] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f11c9737c57]
[strallc:3047212] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x558232c56f5f]
[strallc:3047212] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f11bfc29d90]
[strallc:3047212] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f11bfc29e40]
[strallc:3047212] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x558232c57055]
[strallc:3047212] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 27 03:51 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.41e-06)

Running unit tests ...

[strallc:3047219] *** Process received signal ***
[strallc:3047219] Signal: Floating point exception (8)
[strallc:3047219] Signal code: Invalid floating point operation (7)
[strallc:3047219] Failing at address: 0x7f4427548120
[strallc:3047219] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f442c842520]
[strallc:3047219] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4427548120]
[strallc:3047219] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f44274c8c1a]
[strallc:3047219] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f44275683e3]
[strallc:3047219] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4427264a13]
[strallc:3047219] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4427320ce5]
[strallc:3047219] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f44278f02c3]
[strallc:3047219] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f44278f97f9]
[strallc:3047219] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f442789a628]
[strallc:3047219] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f442789dc2d]
[strallc:3047219] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f442789dea9]
[strallc:3047219] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f442ceafd23]
[strallc:3047219] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f442d97848f]
[strallc:3047219] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f442d987d75]
[strallc:3047219] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f4436209540]
[strallc:3047219] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55fff0f8d562]
[strallc:3047219] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f442d9e01cb]
[strallc:3047219] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f442d9e6183]
[strallc:3047219] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f442d9e8093]
[strallc:3047219] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f442d9e8c57]
[strallc:3047219] [20] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55fff0f8b84f]
[strallc:3047219] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f442c829d90]
[strallc:3047219] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f442c829e40]
[strallc:3047219] [23] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55fff0f8b945]
[strallc:3047219] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 27 03:51 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.49e-06)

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
             time for copying A into supernodes:                0.000048 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000102 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000053 s

TachoSolver: Release
====================
[Passed] (0.000765 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000224 sec)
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
             total time spent:                                  0.000007 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.000231 sec)
[strallc:3047226] *** Process received signal ***
[strallc:3047226] Signal: Floating point exception (8)
[strallc:3047226] Signal code: Invalid floating point operation (7)
[strallc:3047226] Failing at address: 0x7f3101348120
[strallc:3047226] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3106842520]
[strallc:3047226] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3101348120]
[strallc:3047226] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f31012c8c1a]
[strallc:3047226] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f31013683e3]
[strallc:3047226] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3101064a13]
[strallc:3047226] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3101120ce5]
[strallc:3047226] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f31016f02c3]
[strallc:3047226] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f31016f97f9]
[strallc:3047226] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f310169a628]
[strallc:3047226] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f310169dc2d]
[strallc:3047226] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f310169dea9]
[strallc:3047226] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3107934d23]
[strallc:3047226] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f31079a948f]
[strallc:3047226] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f31079b8d75]
[strallc:3047226] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3110f54da5]
[strallc:3047226] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3110f55285]
[strallc:3047226] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5632b312fb56]
[strallc:3047226] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3107ab91cb]
[strallc:3047226] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3107abf183]
[strallc:3047226] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3107ac1093]
[strallc:3047226] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3107ac1c57]
[strallc:3047226] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5632b3121fff]
[strallc:3047226] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3106829d90]
[strallc:3047226] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3106829e40]
[strallc:3047226] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5632b31220f5]
[strallc:3047226] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 27 03:51 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.84e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000273 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (8.7e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000131 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (6.04e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.86e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (3.23e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (3.04e-05 sec)
[strallc:3047233] *** Process received signal ***
[strallc:3047233] Signal: Floating point exception (8)
[strallc:3047233] Signal code: Invalid floating point operation (7)
[strallc:3047233] Failing at address: 0x7efefa548120
[strallc:3047233] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efeffe42520]
[strallc:3047233] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efefa548120]
[strallc:3047233] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efefa4c8c1a]
[strallc:3047233] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efefa5683e3]
[strallc:3047233] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efefa264a13]
[strallc:3047233] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efefa320ce5]
[strallc:3047233] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efefa8f02c3]
[strallc:3047233] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efefa8f97f9]
[strallc:3047233] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efefa89a628]
[strallc:3047233] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efefa89dc2d]
[strallc:3047233] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7efefa89dea9]
[strallc:3047233] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7eff00984d23]
[strallc:3047233] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7eff00f0148f]
[strallc:3047233] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7eff00f10d75]
[strallc:3047233] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7eff09f2dda5]
[strallc:3047233] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7eff09f2e285]
[strallc:3047233] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x558516481ca8]
[strallc:3047233] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7eff09efa1cb]
[strallc:3047233] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7eff09f00183]
[strallc:3047233] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7eff09f02093]
[strallc:3047233] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7eff09f02c57]
[strallc:3047233] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x558516478e1f]
[strallc:3047233] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efeffe29d90]
[strallc:3047233] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efeffe29e40]
[strallc:3047233] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x558516478f15]
[strallc:3047233] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 27 03:51 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

[strallc:3047240] *** Process received signal ***
[strallc:3047240] Signal: Floating point exception (8)
[strallc:3047240] Signal code: Invalid floating point operation (7)
[strallc:3047240] Failing at address: 0x7fce93148120
[strallc:3047240] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fce98a42520]
[strallc:3047240] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fce93148120]
[strallc:3047240] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fce930c8c1a]
[strallc:3047240] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fce931683e3]
[strallc:3047240] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fce92e64a13]
[strallc:3047240] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fce92f20ce5]
[strallc:3047240] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fce934f02c3]
[strallc:3047240] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fce934f97f9]
[strallc:3047240] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fce9349a628]
[strallc:3047240] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fce9349dc2d]
[strallc:3047240] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7fce9349dea9]
[strallc:3047240] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7fce9a22ed23]
[strallc:3047240] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fce9a2b048f]
[strallc:3047240] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fce9a2bfd75]
[strallc:3047240] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcea2c84da5]
[strallc:3047240] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcea2c85285]
[strallc:3047240] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x556e7c0eb80f]
[strallc:3047240] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fce9a3e01cb]
[strallc:3047240] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fce9a3e6183]
[strallc:3047240] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fce9a3e8093]
[strallc:3047240] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fce9a3e8c57]
[strallc:3047240] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x556e7c0e7d5f]
[strallc:3047240] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fce98a29d90]
[strallc:3047240] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fce98a29e40]
[strallc:3047240] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x556e7c0e7e55]
[strallc:3047240] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 27 03:51 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.97e-06)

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
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000050 s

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
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

TachoSolver: Release
====================
[Passed] (0.00916 sec)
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
             total time spent:                                  0.000012 s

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
             time for numeric factorization:                    0.000005 s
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
[Passed] (0.00544 sec)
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
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000021 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000073 s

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
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000074 s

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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000059 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000073 s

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
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000071 s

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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000061 s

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
             time for numeric factorization:                    0.000059 s
             total time spent:                                  0.000079 s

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
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000061 s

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
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000053 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000040 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
[Passed] (0.0266 sec)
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
[Passed] (0.00393 sec)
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
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000025 s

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.00399 sec)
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
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000052 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.621790e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000040 s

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
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000037 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000037 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric factorization:                    0.000033 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000039 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
[Passed] (0.02 sec)

Total Time: 0.0693 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 27 03:51 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.22e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.26e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.75e-05 sec)
[strallc:3047254] *** Process received signal ***
[strallc:3047254] Signal: Floating point exception (8)
[strallc:3047254] Signal code: Invalid floating point operation (7)
[strallc:3047254] Failing at address: 0x7f8a2f748120
[strallc:3047254] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8a34a42520]
[strallc:3047254] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8a2f748120]
[strallc:3047254] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8a2f6c8c1a]
[strallc:3047254] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8a2f7683e3]
[strallc:3047254] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8a2f464a13]
[strallc:3047254] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8a2f520ce5]
[strallc:3047254] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8a2faf02c3]
[strallc:3047254] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8a2faf97f9]
[strallc:3047254] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8a2fa9a628]
[strallc:3047254] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8a2fa9dc2d]
[strallc:3047254] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8a2fa9dea9]
[strallc:3047254] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8a35196d23]
[strallc:3047254] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8a35b6a48f]
[strallc:3047254] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8a35b79d75]
[strallc:3047254] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8a3e4a7da5]
[strallc:3047254] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8a3e4a8285]
[strallc:3047254] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55d5e487874b]
[strallc:3047254] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8a35cb91cb]
[strallc:3047254] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8a35cbf183]
[strallc:3047254] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8a35cc1093]
[strallc:3047254] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8a35cc1c57]
[strallc:3047254] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55d5e486829f]
[strallc:3047254] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8a34a29d90]
[strallc:3047254] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8a34a29e40]
[strallc:3047254] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55d5e4868395]
[strallc:3047254] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 27 03:51 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.89e-06)

Running unit tests ...

[strallc:3047261] *** Process received signal ***
[strallc:3047261] Signal: Floating point exception (8)
[strallc:3047261] Signal code: Invalid floating point operation (7)
[strallc:3047261] Failing at address: 0x7ff065148120
[strallc:3047261] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff06a442520]
[strallc:3047261] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff065148120]
[strallc:3047261] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff0650c8c1a]
[strallc:3047261] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff0651683e3]
[strallc:3047261] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff064e64a13]
[strallc:3047261] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff064f20ce5]
[strallc:3047261] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff0654f02c3]
[strallc:3047261] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff0654f97f9]
[strallc:3047261] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff06549a628]
[strallc:3047261] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff06549dc2d]
[strallc:3047261] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff06549dea9]
[strallc:3047261] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff06af96d23]
[strallc:3047261] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff06b51248f]
[strallc:3047261] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff06b521d75]
[strallc:3047261] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff073f3bda5]
[strallc:3047261] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff073f3c285]
[strallc:3047261] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564a0a9bc888]
[strallc:3047261] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff073f081cb]
[strallc:3047261] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff073f0e183]
[strallc:3047261] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff073f10093]
[strallc:3047261] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff073f10c57]
[strallc:3047261] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x564a0a99eaef]
[strallc:3047261] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff06a429d90]
[strallc:3047261] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff06a429e40]
[strallc:3047261] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x564a0a99ebe5]
[strallc:3047261] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 27 03:51 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.78e-06)

Running unit tests ...

[strallc:3047268] *** Process received signal ***
[strallc:3047268] Signal: Floating point exception (8)
[strallc:3047268] Signal code: Invalid floating point operation (7)
[strallc:3047268] Failing at address: 0x7f1e51948120
[strallc:3047268] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1e57242520]
[strallc:3047268] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1e51948120]
[strallc:3047268] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1e518c8c1a]
[strallc:3047268] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1e519683e3]
[strallc:3047268] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1e51664a13]
[strallc:3047268] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-w5gzdgjnmsrruavuenhexg5vh4kx274e/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1e51720ce5]
[strallc:3047268] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1e51cf02c3]
[strallc:3047268] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1e51cf97f9]
[strallc:3047268] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1e51c9a628]
[strallc:3047268] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1e51c9dc2d]
[strallc:3047268] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-pvjr6tia6mmfxyowsd2d47g4s66fbc4d/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1e51c9dea9]
[strallc:3047268] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1e57996d23]
[strallc:3047268] [12] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1e58a5148f]
[strallc:3047268] [13] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1e58a60d75]
[strallc:3047268] [14] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1e612e4da5]
[strallc:3047268] [15] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1e612e5285]
[strallc:3047268] [16] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x562f93711033]
[strallc:3047268] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1e58ab91cb]
[strallc:3047268] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1e58abf183]
[strallc:3047268] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1e58ac1093]
[strallc:3047268] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-pb2tfvtwic6vakait2fgspr2v443fcqy/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1e58ac1c57]
[strallc:3047268] [21] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x562f93708bef]
[strallc:3047268] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1e57229d90]
[strallc:3047268] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1e57229e40]
[strallc:3047268] [24] /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x562f93708ce5]
[strallc:3047268] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 27 03:51 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runTachoSolverUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.33e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.838e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.0393e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000077 s

ExternalInterface:: factorize time 9.7853e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000048 s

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

tacho:: solve time (10) = 0.000295273
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000004 s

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

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000218738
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

ExternalInterface:: analyze time 1.5998e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 6.067e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000046 s

ExternalInterface:: factorize time 6.4722e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000225762
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000011 s

results after refactoring (numeric only) matrix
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000251552
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00147 sec)

Total Time: 0.00157 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 27 03:51 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests
"runMeshMapUnitTests" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.55e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0148 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00687 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00288 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00117 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00533 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.82e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (2.92e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00361 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00344 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00319 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00126 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.0036 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00343 sec)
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
 [FAILED]  (0.00134 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00361 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.1 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.39 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[1614,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.65 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 27 03:51 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-ryj45ch/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 27 03:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (8e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (9e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (1.3e-05 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (6e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (9e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (9.4e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.4e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.6e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.6e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.5e-05 sec)

Total Time: 0.000529 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 27 03:51 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 27 03:51 MST
