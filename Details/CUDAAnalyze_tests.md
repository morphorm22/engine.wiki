Start testing: Nov 27 06:21 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 27 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.43e-06)

Running unit tests ...

[strallc:3775783] *** Process received signal ***
[strallc:3775783] Signal: Floating point exception (8)
[strallc:3775783] Signal code: Invalid floating point operation (7)
[strallc:3775783] Failing at address: 0x7fc01fb48120
[strallc:3775783] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc087a42520]
[strallc:3775783] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc01fb48120]
[strallc:3775783] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc01fac8c1a]
[strallc:3775783] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc01fb683e3]
[strallc:3775783] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc01f864a13]
[strallc:3775783] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc01f920ce5]
[strallc:3775783] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc0716b52c3]
[strallc:3775783] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc0716be7f9]
[strallc:3775783] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc07165f628]
[strallc:3775783] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc071662c2d]
[strallc:3775783] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc071662ea9]
[strallc:3775783] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc089105d23]
[strallc:3775783] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc088590b0f]
[strallc:3775783] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc0885a03e5]
[strallc:3775783] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc0aa2ae35d]
[strallc:3775783] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc0aa2ae585]
[strallc:3775783] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_b953c490_376777018createSquareMatrixEv+0xfa)[0x5627b7fea94a]
[strallc:3775783] [17] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5627b7fec1bd]
[strallc:3775783] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc0891c425b]
[strallc:3775783] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc0891ca223]
[strallc:3775783] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc0891cc133]
[strallc:3775783] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc0891cccf7]
[strallc:3775783] [22] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5627b7fb635f]
[strallc:3775783] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc087a29d90]
[strallc:3775783] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc087a29e40]
[strallc:3775783] [25] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5627b7fb6565]
[strallc:3775783] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.02 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Nov 27 06:21 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runBLASUnitTests" start time: Nov 27 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000183 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.05e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.662 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.05e-05 sec)
[strallc:3775795] *** Process received signal ***
[strallc:3775795] Signal: Floating point exception (8)
[strallc:3775795] Signal code: Invalid floating point operation (7)
[strallc:3775795] Failing at address: 0x7fa1a3948120
[strallc:3775795] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa223642520]
[strallc:3775795] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa1a3948120]
[strallc:3775795] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa1a38c8c1a]
[strallc:3775795] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa1a39683e3]
[strallc:3775795] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa1a3664a13]
[strallc:3775795] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa1a3720ce5]
[strallc:3775795] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa1a60b52c3]
[strallc:3775795] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa1a60be7f9]
[strallc:3775795] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa1a605f628]
[strallc:3775795] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa1a6062c2d]
[strallc:3775795] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa1a6062ea9]
[strallc:3775795] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa223c92d23]
[strallc:3775795] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa228549b0f]
[strallc:3775795] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa2285593e5]
[strallc:3775795] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa22e7bc35d]
[strallc:3775795] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa22e7bc585]
[strallc:3775795] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55a86a083da8]
[strallc:3775795] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa22e75f25b]
[strallc:3775795] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa22e765223]
[strallc:3775795] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa22e767133]
[strallc:3775795] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa22e767cf7]
[strallc:3775795] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(main+0x4f)[0x55a86a08208f]
[strallc:3775795] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa223629d90]
[strallc:3775795] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa223629e40]
[strallc:3775795] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(_start+0x25)[0x55a86a082295]
[strallc:3775795] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.79 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Nov 27 06:21 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectroThermalUnitTests" start time: Nov 27 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.94e-06)

Running unit tests ...

[strallc:3775807] *** Process received signal ***
[strallc:3775807] Signal: Floating point exception (8)
[strallc:3775807] Signal code: Invalid floating point operation (7)
[strallc:3775807] Failing at address: 0x7fd2d9348120
[strallc:3775807] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd341242520]
[strallc:3775807] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd2d9348120]
[strallc:3775807] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd2d92c8c1a]
[strallc:3775807] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd2d93683e3]
[strallc:3775807] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd2d9064a13]
[strallc:3775807] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd2d9120ce5]
[strallc:3775807] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd32aeb52c3]
[strallc:3775807] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd32aebe7f9]
[strallc:3775807] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd32ae5f628]
[strallc:3775807] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd32ae62c2d]
[strallc:3775807] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd32ae62ea9]
[strallc:3775807] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd3418cbd23]
[strallc:3775807] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd341949b0f]
[strallc:3775807] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd3419593e5]
[strallc:3775807] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd36393535d]
[strallc:3775807] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd363935585]
[strallc:3775807] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5646d086d0a2]
[strallc:3775807] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd3425c425b]
[strallc:3775807] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd3425ca223]
[strallc:3775807] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd3425cc133]
[strallc:3775807] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd3425cccf7]
[strallc:3775807] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5646d08652ef]
[strallc:3775807] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd341229d90]
[strallc:3775807] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd341229e40]
[strallc:3775807] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5646d08654f5]
[strallc:3775807] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runElectroThermalUnitTests" end time: Nov 27 06:21 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 27 06:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.51e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000323 sec)
[strallc:3775819] *** Process received signal ***
[strallc:3775819] Signal: Floating point exception (8)
[strallc:3775819] Signal code: Invalid floating point operation (7)
[strallc:3775819] Failing at address: 0x7f5cb9948120
[strallc:3775819] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5d21842520]
[strallc:3775819] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5cb9948120]
[strallc:3775819] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5cb98c8c1a]
[strallc:3775819] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5cb99683e3]
[strallc:3775819] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5cb9664a13]
[strallc:3775819] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5cb9720ce5]
[strallc:3775819] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5d0b4b52c3]
[strallc:3775819] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5d0b4be7f9]
[strallc:3775819] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5d0b45f628]
[strallc:3775819] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5d0b462c2d]
[strallc:3775819] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5d0b462ea9]
[strallc:3775819] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5d21f96d23]
[strallc:3775819] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5d22390b0f]
[strallc:3775819] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5d223a03e5]
[strallc:3775819] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5d43fd735d]
[strallc:3775819] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5d43fd7585]
[strallc:3775819] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b5011b6408]
[strallc:3775819] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5d43f7a25b]
[strallc:3775819] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5d43f80223]
[strallc:3775819] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5d43f82133]
[strallc:3775819] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5d43f82cf7]
[strallc:3775819] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55b5011ad8ff]
[strallc:3775819] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5d21829d90]
[strallc:3775819] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5d21829e40]
[strallc:3775819] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55b5011adb05]
[strallc:3775819] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Nov 27 06:22 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.96e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000174 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000108 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.82e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.64e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.36e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.21e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.24e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.3e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.35e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.2e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.05e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000106 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.15e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.62e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.76e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.47e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.79e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.49e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.4e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.36e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)

Total Time: 0.0015 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 27 06:22 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.19e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000372 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.43e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000256 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000977 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000161 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000971 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000121 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000441 sec)

Total Time: 0.00353 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 27 06:22 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMaterialBasisUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.74e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000231 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (7.08e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000137 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000117 sec)

Total Time: 0.000642 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 27 06:22 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runReadDataUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.08e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.23e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.68e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.78e-05 sec)
[strallc:3775868] *** Process received signal ***
[strallc:3775868] Signal: Floating point exception (8)
[strallc:3775868] Signal code: Invalid floating point operation (7)
[strallc:3775868] Failing at address: 0x7fb867748120
[strallc:3775868] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb8cf642520]
[strallc:3775868] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb867748120]
[strallc:3775868] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb8676c8c1a]
[strallc:3775868] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb8677683e3]
[strallc:3775868] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb867464a13]
[strallc:3775868] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb867520ce5]
[strallc:3775868] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb8b92b52c3]
[strallc:3775868] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb8b92be7f9]
[strallc:3775868] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb8b925f628]
[strallc:3775868] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb8b9262c2d]
[strallc:3775868] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb8b9262ea9]
[strallc:3775868] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb8d0ce5d23]
[strallc:3775868] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb8d0190b0f]
[strallc:3775868] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb8d01a03e5]
[strallc:3775868] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb8f1d3535d]
[strallc:3775868] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb8f1d35585]
[strallc:3775868] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55a01cc723c7]
[strallc:3775868] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb8d0dc425b]
[strallc:3775868] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb8d0dca223]
[strallc:3775868] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb8d0dcc133]
[strallc:3775868] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb8d0dcccf7]
[strallc:3775868] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(main+0x4f)[0x55a01cc6ceef]
[strallc:3775868] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb8cf629d90]
[strallc:3775868] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb8cf629e40]
[strallc:3775868] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(_start+0x25)[0x55a01cc6d0f5]
[strallc:3775868] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Nov 27 06:22 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

[strallc:3775880] *** Process received signal ***
[strallc:3775880] Signal: Floating point exception (8)
[strallc:3775880] Signal code: Invalid floating point operation (7)
[strallc:3775880] Failing at address: 0x7f3f42148120
[strallc:3775880] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3faa042520]
[strallc:3775880] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3f42148120]
[strallc:3775880] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3f420c8c1a]
[strallc:3775880] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3f421683e3]
[strallc:3775880] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3f41e64a13]
[strallc:3775880] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3f41f20ce5]
[strallc:3775880] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3f93cb52c3]
[strallc:3775880] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3f93cbe7f9]
[strallc:3775880] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3f93c5f628]
[strallc:3775880] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3f93c62c2d]
[strallc:3775880] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3f93c62ea9]
[strallc:3775880] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3faa796d23]
[strallc:3775880] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3faab70b0f]
[strallc:3775880] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3faab803e5]
[strallc:3775880] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3fcc7ad35d]
[strallc:3775880] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3fcc7ad585]
[strallc:3775880] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55eeac735e74]
[strallc:3775880] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3fcc75025b]
[strallc:3775880] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3fcc756223]
[strallc:3775880] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3fcc758133]
[strallc:3775880] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3fcc758cf7]
[strallc:3775880] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55eeac731eef]
[strallc:3775880] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3faa029d90]
[strallc:3775880] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3faa029e40]
[strallc:3775880] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55eeac7320f5]
[strallc:3775880] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runPlatoSpatialModelUnitTests" end time: Nov 27 06:22 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElementUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.7e-06)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.85e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.89e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (9.62e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.45e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.96e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (1.94e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.96e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.03e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.42e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.01e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.04e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.95e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.62e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000197 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000172 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.17e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.61e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.41e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.44e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.62e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000132 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.55e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.61e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.22e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.96e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.81e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.37e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.54e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.9e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.92e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.8e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.32e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.16e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.08e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.4e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.05e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.01e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.3e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.4e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.49e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.37e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.04e-05 sec)
[strallc:3775892] *** Process received signal ***
[strallc:3775892] Signal: Floating point exception (8)
[strallc:3775892] Signal code: Invalid floating point operation (7)
[strallc:3775892] Failing at address: 0x7fdfebb48120
[strallc:3775892] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe075042520]
[strallc:3775892] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdfebb48120]
[strallc:3775892] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdfebac8c1a]
[strallc:3775892] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdfebb683e3]
[strallc:3775892] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdfeb864a13]
[strallc:3775892] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdfeb920ce5]
[strallc:3775892] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe03d6b52c3]
[strallc:3775892] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe03d6be7f9]
[strallc:3775892] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe03d65f628]
[strallc:3775892] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe03d662c2d]
[strallc:3775892] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe03d662ea9]
[strallc:3775892] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe074f96d23]
[strallc:3775892] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe075749b0f]
[strallc:3775892] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe0757593e5]
[strallc:3775892] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe0762dc35d]
[strallc:3775892] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe0762dc585]
[strallc:3775892] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x56244944ccb1]
[strallc:3775892] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe075e9125b]
[strallc:3775892] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe075e97223]
[strallc:3775892] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe075e99133]
[strallc:3775892] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe075e99cf7]
[strallc:3775892] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(main+0x4f)[0x56244941198f]
[strallc:3775892] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe075029d90]
[strallc:3775892] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe075029e40]
[strallc:3775892] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(_start+0x25)[0x562449411b95]
[strallc:3775892] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.08 sec
----------------------------------------------------------
Test Failed.
"runElementUnitTests" end time: Nov 27 06:22 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.04e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000271 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.96e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.91e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.98e-06 sec)

Total Time: 0.00043 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 27 06:22 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runTensorNormUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.49e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000333 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000193 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000158 sec)

Total Time: 0.000777 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 27 06:22 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.28e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.43e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.66e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.51e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.47e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.97e-05 sec)

Total Time: 0.000292 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 27 06:22 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermostaticUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000154 sec)
[strallc:3775940] *** Process received signal ***
[strallc:3775940] Signal: Floating point exception (8)
[strallc:3775940] Signal code: Invalid floating point operation (7)
[strallc:3775940] Failing at address: 0x7f6c0b748120
[strallc:3775940] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6c73642520]
[strallc:3775940] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6c0b748120]
[strallc:3775940] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6c0b6c8c1a]
[strallc:3775940] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6c0b7683e3]
[strallc:3775940] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6c0b464a13]
[strallc:3775940] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6c0b520ce5]
[strallc:3775940] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6c5d2b52c3]
[strallc:3775940] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6c5d2be7f9]
[strallc:3775940] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6c5d25f628]
[strallc:3775940] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6c5d262c2d]
[strallc:3775940] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6c5d262ea9]
[strallc:3775940] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6c73d96d23]
[strallc:3775940] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6c74170b0f]
[strallc:3775940] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6c741803e5]
[strallc:3775940] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6c95da235d]
[strallc:3775940] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6c95da2585]
[strallc:3775940] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559442734488]
[strallc:3775940] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6c95d4525b]
[strallc:3775940] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6c95d4b223]
[strallc:3775940] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6c95d4d133]
[strallc:3775940] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6c95d4dcf7]
[strallc:3775940] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55944272292f]
[strallc:3775940] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6c73629d90]
[strallc:3775940] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6c73629e40]
[strallc:3775940] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(_start+0x25)[0x559442722b35]
[strallc:3775940] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Nov 27 06:22 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastostaticUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

[strallc:3775952] *** Process received signal ***
[strallc:3775952] Signal: Floating point exception (8)
[strallc:3775952] Signal code: Invalid floating point operation (7)
[strallc:3775952] Failing at address: 0x7fc149748120
[strallc:3775952] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc1b1642520]
[strallc:3775952] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc149748120]
[strallc:3775952] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc1496c8c1a]
[strallc:3775952] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc1497683e3]
[strallc:3775952] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc149464a13]
[strallc:3775952] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc149520ce5]
[strallc:3775952] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc19b2b52c3]
[strallc:3775952] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc19b2be7f9]
[strallc:3775952] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc19b25f628]
[strallc:3775952] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc19b262c2d]
[strallc:3775952] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc19b262ea9]
[strallc:3775952] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc1b2ce3d23]
[strallc:3775952] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc1b2190b0f]
[strallc:3775952] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc1b21a03e5]
[strallc:3775952] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc1d3e6135d]
[strallc:3775952] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc1d3e61585]
[strallc:3775952] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55a28f5e71f3]
[strallc:3775952] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc1b2dc425b]
[strallc:3775952] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc1b2dca223]
[strallc:3775952] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc1b2dcc133]
[strallc:3775952] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc1b2dcccf7]
[strallc:3775952] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55a28f5d513f]
[strallc:3775952] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc1b1629d90]
[strallc:3775952] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc1b1629e40]
[strallc:3775952] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55a28f5d5345]
[strallc:3775952] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.10 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Nov 27 06:22 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.68e-06)

Running unit tests ...

[strallc:3775964] *** Process received signal ***
[strallc:3775964] Signal: Floating point exception (8)
[strallc:3775964] Signal code: Invalid floating point operation (7)
[strallc:3775964] Failing at address: 0x7f96a5b48120
[strallc:3775964] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f970da42520]
[strallc:3775964] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f96a5b48120]
[strallc:3775964] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f96a5ac8c1a]
[strallc:3775964] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f96a5b683e3]
[strallc:3775964] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f96a5864a13]
[strallc:3775964] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f96a5920ce5]
[strallc:3775964] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f96f76b52c3]
[strallc:3775964] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f96f76be7f9]
[strallc:3775964] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f96f765f628]
[strallc:3775964] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f96f7662c2d]
[strallc:3775964] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f96f7662ea9]
[strallc:3775964] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f970e5ddd23]
[strallc:3775964] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f970ed49b0f]
[strallc:3775964] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f970ed593e5]
[strallc:3775964] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f97302ca35d]
[strallc:3775964] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f97302ca585]
[strallc:3775964] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x561bc0bf0863]
[strallc:3775964] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f973013a25b]
[strallc:3775964] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9730140223]
[strallc:3775964] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9730142133]
[strallc:3775964] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9730142cf7]
[strallc:3775964] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x561bc0bdcd5f]
[strallc:3775964] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f970da29d90]
[strallc:3775964] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f970da29e40]
[strallc:3775964] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x561bc0bdcf65]
[strallc:3775964] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runElastic_Tet10UnitTests" end time: Nov 27 06:22 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermoelasticUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

Running unit tests ...

[strallc:3775976] *** Process received signal ***
[strallc:3775976] Signal: Floating point exception (8)
[strallc:3775976] Signal code: Invalid floating point operation (7)
[strallc:3775976] Failing at address: 0x7f3481148120
[strallc:3775976] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f34e9042520]
[strallc:3775976] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3481148120]
[strallc:3775976] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f34810c8c1a]
[strallc:3775976] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f34811683e3]
[strallc:3775976] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3480e64a13]
[strallc:3775976] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3480f20ce5]
[strallc:3775976] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f34d2cb52c3]
[strallc:3775976] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f34d2cbe7f9]
[strallc:3775976] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f34d2c5f628]
[strallc:3775976] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f34d2c62c2d]
[strallc:3775976] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f34d2c62ea9]
[strallc:3775976] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f34e9796d23]
[strallc:3775976] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f34e9b90b0f]
[strallc:3775976] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f34e9ba03e5]
[strallc:3775976] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f350b7d3605]
[strallc:3775976] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x562e999c59e4]
[strallc:3775976] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f350b77a25b]
[strallc:3775976] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f350b780223]
[strallc:3775976] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f350b782133]
[strallc:3775976] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f350b782cf7]
[strallc:3775976] [20] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x562e999c137f]
[strallc:3775976] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f34e9029d90]
[strallc:3775976] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f34e9029e40]
[strallc:3775976] [23] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x562e999c1585]
[strallc:3775976] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runThermoelasticUnitTests" end time: Nov 27 06:22 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runAugLagStressUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.17e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000146 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.11e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (0.000109 sec)
[strallc:3775988] *** Process received signal ***
[strallc:3775988] Signal: Floating point exception (8)
[strallc:3775988] Signal code: Invalid floating point operation (7)
[strallc:3775988] Failing at address: 0x7fed40b48120
[strallc:3775988] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fed9ee42520]
[strallc:3775988] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fed40b48120]
[strallc:3775988] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fed40ac8c1a]
[strallc:3775988] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fed40b683e3]
[strallc:3775988] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fed40864a13]
[strallc:3775988] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fed40920ce5]
[strallc:3775988] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fed8e8b52c3]
[strallc:3775988] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fed8e8be7f9]
[strallc:3775988] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fed8e85f628]
[strallc:3775988] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fed8e862c2d]
[strallc:3775988] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fed8e862ea9]
[strallc:3775988] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7feda46cbd23]
[strallc:3775988] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7feda4749b0f]
[strallc:3775988] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7feda47593e5]
[strallc:3775988] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fedcb6be35d]
[strallc:3775988] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fedcb6be585]
[strallc:3775988] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55d0a850680e]
[strallc:3775988] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fedaa5c425b]
[strallc:3775988] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fedaa5ca223]
[strallc:3775988] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fedaa5cc133]
[strallc:3775988] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fedaa5cccf7]
[strallc:3775988] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55d0a84f4a6f]
[strallc:3775988] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fed9ee29d90]
[strallc:3775988] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fed9ee29e40]
[strallc:3775988] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55d0a84f4c75]
[strallc:3775988] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressUnitTests" end time: Nov 27 06:22 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectrostaticsUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

[strallc:3776000] *** Process received signal ***
[strallc:3776000] Signal: Floating point exception (8)
[strallc:3776000] Signal code: Invalid floating point operation (7)
[strallc:3776000] Failing at address: 0x7f793cf48120
[strallc:3776000] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f79a4e42520]
[strallc:3776000] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f793cf48120]
[strallc:3776000] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f793cec8c1a]
[strallc:3776000] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f793cf683e3]
[strallc:3776000] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f793cc64a13]
[strallc:3776000] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f793cd20ce5]
[strallc:3776000] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f798eab52c3]
[strallc:3776000] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f798eabe7f9]
[strallc:3776000] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f798ea5f628]
[strallc:3776000] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f798ea62c2d]
[strallc:3776000] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f798ea62ea9]
[strallc:3776000] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f79a54cbd23]
[strallc:3776000] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f79a5549b0f]
[strallc:3776000] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f79a55593e5]
[strallc:3776000] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f79c753235d]
[strallc:3776000] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f79c7532585]
[strallc:3776000] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562d434eeb78]
[strallc:3776000] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f79a61c425b]
[strallc:3776000] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f79a61ca223]
[strallc:3776000] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f79a61cc133]
[strallc:3776000] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f79a61cccf7]
[strallc:3776000] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x562d434e8caf]
[strallc:3776000] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f79a4e29d90]
[strallc:3776000] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f79a4e29e40]
[strallc:3776000] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x562d434e8eb5]
[strallc:3776000] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runElectrostaticsUnitTests" end time: Nov 27 06:22 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectroelasticUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.91e-07)

Running unit tests ...

[strallc:3776012] *** Process received signal ***
[strallc:3776012] Signal: Floating point exception (8)
[strallc:3776012] Signal code: Invalid floating point operation (7)
[strallc:3776012] Failing at address: 0x7fb881948120
[strallc:3776012] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb8e9842520]
[strallc:3776012] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb881948120]
[strallc:3776012] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb8818c8c1a]
[strallc:3776012] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb8819683e3]
[strallc:3776012] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb881664a13]
[strallc:3776012] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb881720ce5]
[strallc:3776012] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb8d34b52c3]
[strallc:3776012] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb8d34be7f9]
[strallc:3776012] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb8d345f628]
[strallc:3776012] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb8d3462c2d]
[strallc:3776012] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb8d3462ea9]
[strallc:3776012] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb8e9f96d23]
[strallc:3776012] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb8ea390b0f]
[strallc:3776012] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb8ea3a03e5]
[strallc:3776012] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb90c02135d]
[strallc:3776012] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb90c021585]
[strallc:3776012] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x560842983960]
[strallc:3776012] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb90bfc425b]
[strallc:3776012] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb90bfca223]
[strallc:3776012] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb90bfcc133]
[strallc:3776012] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb90bfcccf7]
[strallc:3776012] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5608429808ff]
[strallc:3776012] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb8e9829d90]
[strallc:3776012] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb8e9829e40]
[strallc:3776012] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x560842980b05]
[strallc:3776012] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.02 sec
----------------------------------------------------------
Test Failed.
"runElectroelasticUnitTests" end time: Nov 27 06:22 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.06e-06)

Running unit tests ...

[strallc:3776024] *** Process received signal ***
[strallc:3776024] Signal: Floating point exception (8)
[strallc:3776024] Signal code: Invalid floating point operation (7)
[strallc:3776024] Failing at address: 0x7f0796548120
[strallc:3776024] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f07fe442520]
[strallc:3776024] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0796548120]
[strallc:3776024] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f07964c8c1a]
[strallc:3776024] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f07965683e3]
[strallc:3776024] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0796264a13]
[strallc:3776024] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0796320ce5]
[strallc:3776024] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f07e80b52c3]
[strallc:3776024] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f07e80be7f9]
[strallc:3776024] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f07e805f628]
[strallc:3776024] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f07e8062c2d]
[strallc:3776024] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f07e8062ea9]
[strallc:3776024] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f07fefddd23]
[strallc:3776024] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f07ff749b0f]
[strallc:3776024] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f07ff7593e5]
[strallc:3776024] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f0820ccb605]
[strallc:3776024] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x5628325e07c3]
[strallc:3776024] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0820b3f25b]
[strallc:3776024] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0820b45223]
[strallc:3776024] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0820b47133]
[strallc:3776024] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0820b47cf7]
[strallc:3776024] [20] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5628325dd4cf]
[strallc:3776024] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f07fe429d90]
[strallc:3776024] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f07fe429e40]
[strallc:3776024] [23] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5628325dd6d5]
[strallc:3776024] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runSolutionFunctionUnitTests" end time: Nov 27 06:22 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.9e-06)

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
             time for copying A into supernodes:                0.000064 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000065 s

TachoSolver: Release
====================
[Passed] (0.000982 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000315 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000015 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000026 s

TachoSolver: Release
====================
[Passed] (0.000513 sec)
[strallc:3776036] *** Process received signal ***
[strallc:3776036] Signal: Floating point exception (8)
[strallc:3776036] Signal code: Invalid floating point operation (7)
[strallc:3776036] Failing at address: 0x7f4a4af48120
[strallc:3776036] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4ab0642520]
[strallc:3776036] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4a4af48120]
[strallc:3776036] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4a4aec8c1a]
[strallc:3776036] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4a4af683e3]
[strallc:3776036] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4a4ac64a13]
[strallc:3776036] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4a4ad20ce5]
[strallc:3776036] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4a720b52c3]
[strallc:3776036] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4a720be7f9]
[strallc:3776036] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4a7205f628]
[strallc:3776036] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4a72062c2d]
[strallc:3776036] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4a72062ea9]
[strallc:3776036] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4ab114cd23]
[strallc:3776036] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4ab0c62b0f]
[strallc:3776036] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4ab0c723e5]
[strallc:3776036] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4ad591235d]
[strallc:3776036] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4ad5912585]
[strallc:3776036] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x56500b4ce0f6]
[strallc:3776036] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4ab13c425b]
[strallc:3776036] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4ab13ca223]
[strallc:3776036] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4ab13cc133]
[strallc:3776036] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4ab13cccf7]
[strallc:3776036] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x56500b4b3adf]
[strallc:3776036] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4ab0629d90]
[strallc:3776036] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4ab0629e40]
[strallc:3776036] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x56500b4b3ce5]
[strallc:3776036] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runSolverInterfaceUnitTests" end time: Nov 27 06:22 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000189 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000122 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000179 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000176 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000161 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000127 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000119 sec)
[strallc:3776048] *** Process received signal ***
[strallc:3776048] Signal: Floating point exception (8)
[strallc:3776048] Signal code: Invalid floating point operation (7)
[strallc:3776048] Failing at address: 0x7f4b6bb48120
[strallc:3776048] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4bc9e42520]
[strallc:3776048] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4b6bb48120]
[strallc:3776048] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4b6bac8c1a]
[strallc:3776048] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4b6bb683e3]
[strallc:3776048] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4b6b864a13]
[strallc:3776048] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4b6b920ce5]
[strallc:3776048] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4bb98b52c3]
[strallc:3776048] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4bb98be7f9]
[strallc:3776048] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4bb985f628]
[strallc:3776048] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4bb9862c2d]
[strallc:3776048] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4bb9862ea9]
[strallc:3776048] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4bcb196d23]
[strallc:3776048] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4bcf349b0f]
[strallc:3776048] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4bcf3593e5]
[strallc:3776048] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4bf65d435d]
[strallc:3776048] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4bf65d4585]
[strallc:3776048] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5602b1b8ce09]
[strallc:3776048] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4bf657725b]
[strallc:3776048] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4bf657d223]
[strallc:3776048] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4bf657f133]
[strallc:3776048] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4bf657fcf7]
[strallc:3776048] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x5602b1b81e1f]
[strallc:3776048] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4bc9e29d90]
[strallc:3776048] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4bc9e29e40]
[strallc:3776048] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x5602b1b82025]
[strallc:3776048] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.02 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressCriterionUnitTests" end time: Nov 27 06:22 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.89e-06)

Running unit tests ...

[strallc:3776060] *** Process received signal ***
[strallc:3776060] Signal: Floating point exception (8)
[strallc:3776060] Signal code: Invalid floating point operation (7)
[strallc:3776060] Failing at address: 0x7f7ee3f48120
[strallc:3776060] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7f42242520]
[strallc:3776060] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7ee3f48120]
[strallc:3776060] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7ee3ec8c1a]
[strallc:3776060] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7ee3f683e3]
[strallc:3776060] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7ee3c64a13]
[strallc:3776060] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7ee3d20ce5]
[strallc:3776060] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7f31cb52c3]
[strallc:3776060] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7f31cbe7f9]
[strallc:3776060] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7f31c5f628]
[strallc:3776060] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7f31c62c2d]
[strallc:3776060] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7f31c62ea9]
[strallc:3776060] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7f47b05d23]
[strallc:3776060] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7f43549b0f]
[strallc:3776060] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7f435593e5]
[strallc:3776060] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7f6e9d435d]
[strallc:3776060] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7f6e9d4585]
[strallc:3776060] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x560f78a12e95]
[strallc:3776060] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7f47bc425b]
[strallc:3776060] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7f47bca223]
[strallc:3776060] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7f47bcc133]
[strallc:3776060] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7f47bcccf7]
[strallc:3776060] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x560f78a08fef]
[strallc:3776060] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7f42229d90]
[strallc:3776060] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7f42229e40]
[strallc:3776060] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x560f78a091f5]
[strallc:3776060] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runMultipointConstraintUnitTests" end time: Nov 27 06:22 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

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
             time for copying A into supernodes:                0.000071 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000126 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000068 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000030 s

TachoSolver: Release
====================
[Passed] (0.693 sec)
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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0255 sec)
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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000097 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000058 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000108 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000064 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000059 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000062 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.307357e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.85824706e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     6.57252031e-13
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.53477231e-12
1.00000000e-04     8.76490047e+00     8.76490047e+00     8.44320169e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     8.00895350e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     6.95586344e-09
TachoSolver: Release
====================
[Passed] (0.249 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0312 sec)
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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000019 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000039 s

TachoSolver: Release
====================
[Passed] (0.0259 sec)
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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000023 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000037 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000078 s
             total time spent:                                  0.000116 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000065 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000081 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000058 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000077 s
             total time spent:                                  0.000117 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.471050e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     9.28590538e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     1.09645626e-12
1.00000000e-03     2.24863477e+00     2.24863477e+00     3.00950376e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     4.52522464e-11
1.00000000e-05     2.24863477e+00     2.24863477e+00     3.78506115e-11
1.00000000e-06     2.24863477e+00     2.24863478e+00     9.25841714e-09
TachoSolver: Release
====================
[Passed] (0.25 sec)

Total Time: 1.28 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.47 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 27 06:22 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000153 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.52e-05 sec)
[strallc:3776084] *** Process received signal ***
[strallc:3776084] Signal: Floating point exception (8)
[strallc:3776084] Signal code: Invalid floating point operation (7)
[strallc:3776084] Failing at address: 0x7f10d5748120
[strallc:3776084] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f113d642520]
[strallc:3776084] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f10d5748120]
[strallc:3776084] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f10d56c8c1a]
[strallc:3776084] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f10d57683e3]
[strallc:3776084] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f10d5464a13]
[strallc:3776084] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f10d5520ce5]
[strallc:3776084] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f11272b52c3]
[strallc:3776084] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f11272be7f9]
[strallc:3776084] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f112725f628]
[strallc:3776084] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1127262c2d]
[strallc:3776084] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1127262ea9]
[strallc:3776084] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f113dd96d23]
[strallc:3776084] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f113e170b0f]
[strallc:3776084] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f113e1803e5]
[strallc:3776084] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f115fd9a35d]
[strallc:3776084] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f115fd9a585]
[strallc:3776084] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x556f1cbf7e0b]
[strallc:3776084] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f115fd3d25b]
[strallc:3776084] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f115fd43223]
[strallc:3776084] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f115fd45133]
[strallc:3776084] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f115fd45cf7]
[strallc:3776084] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x556f1cbe12cf]
[strallc:3776084] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f113d629d90]
[strallc:3776084] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f113d629e40]
[strallc:3776084] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x556f1cbe14d5]
[strallc:3776084] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.00 sec
----------------------------------------------------------
Test Failed.
"runElastostaticTotalLagrangianUnitTests" end time: Nov 27 06:22 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.49e-06)

Running unit tests ...

[strallc:3776096] *** Process received signal ***
[strallc:3776096] Signal: Floating point exception (8)
[strallc:3776096] Signal code: Invalid floating point operation (7)
[strallc:3776096] Failing at address: 0x7fa466348120
[strallc:3776096] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa4ce242520]
[strallc:3776096] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa466348120]
[strallc:3776096] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa4662c8c1a]
[strallc:3776096] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa4663683e3]
[strallc:3776096] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa466064a13]
[strallc:3776096] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa466120ce5]
[strallc:3776096] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa4b7eb52c3]
[strallc:3776096] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa4b7ebe7f9]
[strallc:3776096] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa4b7e5f628]
[strallc:3776096] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa4b7e62c2d]
[strallc:3776096] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa4b7e62ea9]
[strallc:3776096] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa4cf905d23]
[strallc:3776096] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa4ced90b0f]
[strallc:3776096] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa4ceda03e5]
[strallc:3776096] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa4f0abb35d]
[strallc:3776096] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa4f0abb585]
[strallc:3776096] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55a192966d01]
[strallc:3776096] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa4cf9c425b]
[strallc:3776096] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa4cf9ca223]
[strallc:3776096] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa4cf9cc133]
[strallc:3776096] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa4cf9cccf7]
[strallc:3776096] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55a19294392f]
[strallc:3776096] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa4ce229d90]
[strallc:3776096] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa4ce229e40]
[strallc:3776096] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55a192943b35]
[strallc:3776096] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.07 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 27 06:22 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

[strallc:3776108] *** Process received signal ***
[strallc:3776108] Signal: Floating point exception (8)
[strallc:3776108] Signal code: Invalid floating point operation (7)
[strallc:3776108] Failing at address: 0x7f8660748120
[strallc:3776108] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f86bea42520]
[strallc:3776108] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8660748120]
[strallc:3776108] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f86606c8c1a]
[strallc:3776108] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f86607683e3]
[strallc:3776108] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8660464a13]
[strallc:3776108] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8660520ce5]
[strallc:3776108] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f86ae4b52c3]
[strallc:3776108] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f86ae4be7f9]
[strallc:3776108] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f86ae45f628]
[strallc:3776108] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f86ae462c2d]
[strallc:3776108] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f86ae462ea9]
[strallc:3776108] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f86c42cbd23]
[strallc:3776108] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f86c4349b0f]
[strallc:3776108] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f86c43593e5]
[strallc:3776108] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f86eb28635d]
[strallc:3776108] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f86eb286585]
[strallc:3776108] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5602c83afad3]
[strallc:3776108] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f86ca1c425b]
[strallc:3776108] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f86ca1ca223]
[strallc:3776108] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f86ca1cc133]
[strallc:3776108] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f86ca1cccf7]
[strallc:3776108] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5602c839e1ff]
[strallc:3776108] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f86bea29d90]
[strallc:3776108] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f86bea29e40]
[strallc:3776108] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5602c839e405]
[strallc:3776108] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Nov 27 06:22 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runTachoSolverUnitTests" start time: Nov 27 06:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.4e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.4428e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.214e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000076 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000129 s

ExternalInterface:: factorize time 0.000151491
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000057 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

tacho:: solve time (10) = 0.000379715
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000014 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000317954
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

ExternalInterface:: analyze time 4.728e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.814e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000048 s

ExternalInterface:: factorize time 5.9684e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000041 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000036 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000377845
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000020 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000350337
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00229 sec)

Total Time: 0.00238 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 27 06:23 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMeshMapUnitTests" start time: Nov 27 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0117 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00742 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.0047 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00218 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00675 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000186 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.98e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00617 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0061 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.0057 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00291 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00674 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00632 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00346 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00677 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.226 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.25 sec)

Total Time: 8.59 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.72 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Nov 27 06:23 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 27 06:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.4e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (8e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (7e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (9e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (9.4e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.6e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (2.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.4e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.6e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.7e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.6e-05 sec)

Total Time: 0.000508 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 27 06:23 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 27 06:23 MST
