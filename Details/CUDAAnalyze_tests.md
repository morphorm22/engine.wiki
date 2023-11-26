Start testing: Nov 26 14:12 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 26 14:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.41e-06)

Running unit tests ...

[strallc:552018] *** Process received signal ***
[strallc:552018] Signal: Floating point exception (8)
[strallc:552018] Signal code: Invalid floating point operation (7)
[strallc:552018] Failing at address: 0x7f06b7b48120
[strallc:552018] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f071fa42520]
[strallc:552018] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f06b7b48120]
[strallc:552018] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f06b7ac8c1a]
[strallc:552018] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f06b7b683e3]
[strallc:552018] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f06b7864a13]
[strallc:552018] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f06b7920ce5]
[strallc:552018] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f07096b52c3]
[strallc:552018] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f07096be7f9]
[strallc:552018] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f070965f628]
[strallc:552018] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0709662c2d]
[strallc:552018] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0709662ea9]
[strallc:552018] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f07210c1d23]
[strallc:552018] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0720590b0f]
[strallc:552018] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f07205a03e5]
[strallc:552018] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f074223e35d]
[strallc:552018] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f074223e585]
[strallc:552018] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests64_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_628054b6_54400818createSquareMatrixEv+0xfa)[0x55fed0cba94a]
[strallc:552018] [17] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55fed0cbc1bd]
[strallc:552018] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f07211c425b]
[strallc:552018] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f07211ca223]
[strallc:552018] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f07211cc133]
[strallc:552018] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f07211cccf7]
[strallc:552018] [22] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55fed0c8635f]
[strallc:552018] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f071fa29d90]
[strallc:552018] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f071fa29e40]
[strallc:552018] [25] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55fed0c86565]
[strallc:552018] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 26 14:12 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runBLASUnitTests" start time: Nov 26 14:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000196 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (9.5e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.663 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.45e-05 sec)
[strallc:552030] *** Process received signal ***
[strallc:552030] Signal: Floating point exception (8)
[strallc:552030] Signal code: Invalid floating point operation (7)
[strallc:552030] Failing at address: 0x7f2852348120
[strallc:552030] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f28d2042520]
[strallc:552030] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2852348120]
[strallc:552030] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f28522c8c1a]
[strallc:552030] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f28523683e3]
[strallc:552030] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2852064a13]
[strallc:552030] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2852120ce5]
[strallc:552030] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2854ab52c3]
[strallc:552030] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2854abe7f9]
[strallc:552030] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2854a5f628]
[strallc:552030] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2854a62c2d]
[strallc:552030] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2854a62ea9]
[strallc:552030] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f28d2796d23]
[strallc:552030] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f28d7349b0f]
[strallc:552030] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f28d73593e5]
[strallc:552030] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f28dd24a35d]
[strallc:552030] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f28dd24a585]
[strallc:552030] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x563189e69da8]
[strallc:552030] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f28dd1ed25b]
[strallc:552030] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f28dd1f3223]
[strallc:552030] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f28dd1f5133]
[strallc:552030] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f28dd1f5cf7]
[strallc:552030] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(main+0x4f)[0x563189e6808f]
[strallc:552030] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f28d2029d90]
[strallc:552030] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f28d2029e40]
[strallc:552030] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(_start+0x25)[0x563189e68295]
[strallc:552030] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.82 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Nov 26 14:12 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectroThermalUnitTests" start time: Nov 26 14:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.02e-06)

Running unit tests ...

[strallc:552042] *** Process received signal ***
[strallc:552042] Signal: Floating point exception (8)
[strallc:552042] Signal code: Invalid floating point operation (7)
[strallc:552042] Failing at address: 0x7f0660748120
[strallc:552042] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f06c8642520]
[strallc:552042] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0660748120]
[strallc:552042] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f06606c8c1a]
[strallc:552042] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f06607683e3]
[strallc:552042] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0660464a13]
[strallc:552042] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0660520ce5]
[strallc:552042] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f06b22b52c3]
[strallc:552042] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f06b22be7f9]
[strallc:552042] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f06b225f628]
[strallc:552042] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f06b2262c2d]
[strallc:552042] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f06b2262ea9]
[strallc:552042] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f06c8d96d23]
[strallc:552042] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f06c9190b0f]
[strallc:552042] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f06c91a03e5]
[strallc:552042] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f06eadeb35d]
[strallc:552042] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f06eadeb585]
[strallc:552042] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5567669230a2]
[strallc:552042] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f06ead8e25b]
[strallc:552042] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f06ead94223]
[strallc:552042] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f06ead96133]
[strallc:552042] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f06ead96cf7]
[strallc:552042] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55676691b2ef]
[strallc:552042] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f06c8629d90]
[strallc:552042] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f06c8629e40]
[strallc:552042] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55676691b4f5]
[strallc:552042] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 26 14:12 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 26 14:12 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.00032 sec)
[strallc:552054] *** Process received signal ***
[strallc:552054] Signal: Floating point exception (8)
[strallc:552054] Signal code: Invalid floating point operation (7)
[strallc:552054] Failing at address: 0x7f864b148120
[strallc:552054] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f86b3042520]
[strallc:552054] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f864b148120]
[strallc:552054] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f864b0c8c1a]
[strallc:552054] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f864b1683e3]
[strallc:552054] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f864ae64a13]
[strallc:552054] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f864af20ce5]
[strallc:552054] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f869ccb52c3]
[strallc:552054] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f869ccbe7f9]
[strallc:552054] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f869cc5f628]
[strallc:552054] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f869cc62c2d]
[strallc:552054] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f869cc62ea9]
[strallc:552054] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f86b46ded23]
[strallc:552054] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f86b3b90b0f]
[strallc:552054] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f86b3ba03e5]
[strallc:552054] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f86d585c35d]
[strallc:552054] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f86d585c585]
[strallc:552054] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557b85199408]
[strallc:552054] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f86b47c425b]
[strallc:552054] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f86b47ca223]
[strallc:552054] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f86b47cc133]
[strallc:552054] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f86b47cccf7]
[strallc:552054] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x557b851908ff]
[strallc:552054] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f86b3029d90]
[strallc:552054] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f86b3029e40]
[strallc:552054] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x557b85190b05]
[strallc:552054] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 26 14:13 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.73e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000166 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000112 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.85e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.8e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.34e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.2e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.23e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.28e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.25e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.2e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.06e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000108 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.01e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.81e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.61e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.69e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.54e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.76e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.4e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.37e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.36e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)

Total Time: 0.00149 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 26 14:13 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00036 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.53e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000252 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000989 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000159 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000974 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000116 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000441 sec)

Total Time: 0.00355 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 26 14:13 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMaterialBasisUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000233 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.57e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000134 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000115 sec)

Total Time: 0.000639 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 26 14:13 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runReadDataUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.95e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.32e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.45e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.84e-05 sec)
[strallc:552102] *** Process received signal ***
[strallc:552102] Signal: Floating point exception (8)
[strallc:552102] Signal code: Invalid floating point operation (7)
[strallc:552102] Failing at address: 0x7fe007148120
[strallc:552102] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe06f042520]
[strallc:552102] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe007148120]
[strallc:552102] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe0070c8c1a]
[strallc:552102] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe0071683e3]
[strallc:552102] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe006e64a13]
[strallc:552102] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe006f20ce5]
[strallc:552102] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe058cb52c3]
[strallc:552102] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe058cbe7f9]
[strallc:552102] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe058c5f628]
[strallc:552102] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe058c62c2d]
[strallc:552102] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe058c62ea9]
[strallc:552102] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe0706c6d23]
[strallc:552102] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe06fb90b0f]
[strallc:552102] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe06fba03e5]
[strallc:552102] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe09171835d]
[strallc:552102] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe091718585]
[strallc:552102] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56232ddc53c7]
[strallc:552102] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe0707c425b]
[strallc:552102] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe0707ca223]
[strallc:552102] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe0707cc133]
[strallc:552102] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe0707cccf7]
[strallc:552102] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(main+0x4f)[0x56232ddbfeef]
[strallc:552102] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe06f029d90]
[strallc:552102] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe06f029e40]
[strallc:552102] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(_start+0x25)[0x56232ddc00f5]
[strallc:552102] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Nov 26 14:13 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.28e-06)

Running unit tests ...

[strallc:552114] *** Process received signal ***
[strallc:552114] Signal: Floating point exception (8)
[strallc:552114] Signal code: Invalid floating point operation (7)
[strallc:552114] Failing at address: 0x7f38b2b48120
[strallc:552114] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f391aa42520]
[strallc:552114] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f38b2b48120]
[strallc:552114] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f38b2ac8c1a]
[strallc:552114] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f38b2b683e3]
[strallc:552114] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f38b2864a13]
[strallc:552114] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f38b2920ce5]
[strallc:552114] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f39046b52c3]
[strallc:552114] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f39046be7f9]
[strallc:552114] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f390465f628]
[strallc:552114] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3904662c2d]
[strallc:552114] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3904662ea9]
[strallc:552114] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f391b196d23]
[strallc:552114] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f391b570b0f]
[strallc:552114] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f391b5803e5]
[strallc:552114] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f393d19435d]
[strallc:552114] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f393d194585]
[strallc:552114] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x561bf59b3e74]
[strallc:552114] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f393d13725b]
[strallc:552114] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f393d13d223]
[strallc:552114] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f393d13f133]
[strallc:552114] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f393d13fcf7]
[strallc:552114] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x561bf59afeef]
[strallc:552114] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f391aa29d90]
[strallc:552114] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f391aa29e40]
[strallc:552114] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x561bf59b00f5]
[strallc:552114] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 26 14:13 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElementUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.1e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.19e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.75e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000105 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.33e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.31e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (1.97e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.84e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.01e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.38e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.14e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.19e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.85e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.02e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000201 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000174 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.18e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.57e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.36e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.48e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.86e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.66e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.67e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.31e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.96e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.89e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.43e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.57e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.94e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.81e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.92e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.42e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.27e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.04e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.41e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.06e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.01e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.32e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.05e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.68e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.33e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.07e-05 sec)
[strallc:552126] *** Process received signal ***
[strallc:552126] Signal: Floating point exception (8)
[strallc:552126] Signal code: Invalid floating point operation (7)
[strallc:552126] Failing at address: 0x7f1a70d48120
[strallc:552126] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1afa242520]
[strallc:552126] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1a70d48120]
[strallc:552126] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1a70cc8c1a]
[strallc:552126] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1a70d683e3]
[strallc:552126] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1a70a64a13]
[strallc:552126] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1a70b20ce5]
[strallc:552126] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1ac28b52c3]
[strallc:552126] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1ac28be7f9]
[strallc:552126] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1ac285f628]
[strallc:552126] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1ac2862c2d]
[strallc:552126] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1ac2862ea9]
[strallc:552126] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1afa84ed23]
[strallc:552126] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1afa949b0f]
[strallc:552126] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1afa9593e5]
[strallc:552126] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1afb48c35d]
[strallc:552126] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1afb48c585]
[strallc:552126] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55f5abb12cb1]
[strallc:552126] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1afb2fc25b]
[strallc:552126] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1afb302223]
[strallc:552126] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1afb304133]
[strallc:552126] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1afb304cf7]
[strallc:552126] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(main+0x4f)[0x55f5abad798f]
[strallc:552126] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1afa229d90]
[strallc:552126] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1afa229e40]
[strallc:552126] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(_start+0x25)[0x55f5abad7b95]
[strallc:552126] *** End of error message ***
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
"runElementUnitTests" end time: Nov 26 14:13 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.81e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000255 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.83e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.91e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.77e-06 sec)

Total Time: 0.000409 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 26 14:13 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runTensorNormUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.09e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000333 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000198 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000158 sec)

Total Time: 0.000782 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 26 14:13 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (4.02e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.66e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.51e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.46e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.37e-05 sec)

Total Time: 0.00031 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 26 14:13 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermostaticUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000158 sec)
[strallc:552174] *** Process received signal ***
[strallc:552174] Signal: Floating point exception (8)
[strallc:552174] Signal code: Invalid floating point operation (7)
[strallc:552174] Failing at address: 0x7fa762548120
[strallc:552174] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa7ca442520]
[strallc:552174] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa762548120]
[strallc:552174] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa7624c8c1a]
[strallc:552174] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa7625683e3]
[strallc:552174] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa762264a13]
[strallc:552174] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa762320ce5]
[strallc:552174] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa7b40b52c3]
[strallc:552174] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa7b40be7f9]
[strallc:552174] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa7b405f628]
[strallc:552174] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa7b4062c2d]
[strallc:552174] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa7b4062ea9]
[strallc:552174] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa7cbb03d23]
[strallc:552174] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa7caf90b0f]
[strallc:552174] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa7cafa03e5]
[strallc:552174] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa7ecc8135d]
[strallc:552174] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa7ecc81585]
[strallc:552174] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5622fe5d9488]
[strallc:552174] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa7cbbc425b]
[strallc:552174] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa7cbbca223]
[strallc:552174] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa7cbbcc133]
[strallc:552174] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa7cbbcccf7]
[strallc:552174] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5622fe5c792f]
[strallc:552174] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa7ca429d90]
[strallc:552174] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa7ca429e40]
[strallc:552174] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5622fe5c7b35]
[strallc:552174] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Nov 26 14:13 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastostaticUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.47e-06)

Running unit tests ...

[strallc:552186] *** Process received signal ***
[strallc:552186] Signal: Floating point exception (8)
[strallc:552186] Signal code: Invalid floating point operation (7)
[strallc:552186] Failing at address: 0x7effd3d48120
[strallc:552186] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f003bc42520]
[strallc:552186] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7effd3d48120]
[strallc:552186] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7effd3cc8c1a]
[strallc:552186] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7effd3d683e3]
[strallc:552186] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7effd3a64a13]
[strallc:552186] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7effd3b20ce5]
[strallc:552186] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f00258b52c3]
[strallc:552186] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f00258be7f9]
[strallc:552186] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f002585f628]
[strallc:552186] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0025862c2d]
[strallc:552186] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0025862ea9]
[strallc:552186] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f003c7ddd23]
[strallc:552186] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f003cf49b0f]
[strallc:552186] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f003cf593e5]
[strallc:552186] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f005e4d635d]
[strallc:552186] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f005e4d6585]
[strallc:552186] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5564c12d41f3]
[strallc:552186] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f005e34625b]
[strallc:552186] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f005e34c223]
[strallc:552186] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f005e34e133]
[strallc:552186] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f005e34ecf7]
[strallc:552186] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5564c12c213f]
[strallc:552186] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f003bc29d90]
[strallc:552186] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f003bc29e40]
[strallc:552186] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5564c12c2345]
[strallc:552186] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Nov 26 14:13 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

[strallc:552198] *** Process received signal ***
[strallc:552198] Signal: Floating point exception (8)
[strallc:552198] Signal code: Invalid floating point operation (7)
[strallc:552198] Failing at address: 0x7fabd2d48120
[strallc:552198] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fac3ac42520]
[strallc:552198] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fabd2d48120]
[strallc:552198] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fabd2cc8c1a]
[strallc:552198] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fabd2d683e3]
[strallc:552198] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fabd2a64a13]
[strallc:552198] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fabd2b20ce5]
[strallc:552198] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fac248b52c3]
[strallc:552198] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fac248be7f9]
[strallc:552198] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fac2485f628]
[strallc:552198] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fac24862c2d]
[strallc:552198] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fac24862ea9]
[strallc:552198] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fac3b7ddd23]
[strallc:552198] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fac3bf49b0f]
[strallc:552198] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fac3bf593e5]
[strallc:552198] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fac5d4eb35d]
[strallc:552198] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fac5d4eb585]
[strallc:552198] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x557c18b51863]
[strallc:552198] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fac5d35b25b]
[strallc:552198] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fac5d361223]
[strallc:552198] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fac5d363133]
[strallc:552198] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fac5d363cf7]
[strallc:552198] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x557c18b3dd5f]
[strallc:552198] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fac3ac29d90]
[strallc:552198] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fac3ac29e40]
[strallc:552198] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x557c18b3df65]
[strallc:552198] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 26 14:13 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermoelasticUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.07e-06)

Running unit tests ...

[strallc:552210] *** Process received signal ***
[strallc:552210] Signal: Floating point exception (8)
[strallc:552210] Signal code: Invalid floating point operation (7)
[strallc:552210] Failing at address: 0x7f5b3b948120
[strallc:552210] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5ba3842520]
[strallc:552210] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5b3b948120]
[strallc:552210] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5b3b8c8c1a]
[strallc:552210] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5b3b9683e3]
[strallc:552210] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5b3b664a13]
[strallc:552210] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5b3b720ce5]
[strallc:552210] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5b8d4b52c3]
[strallc:552210] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5b8d4be7f9]
[strallc:552210] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5b8d45f628]
[strallc:552210] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5b8d462c2d]
[strallc:552210] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5b8d462ea9]
[strallc:552210] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5ba4f05d23]
[strallc:552210] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5ba4390b0f]
[strallc:552210] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5ba43a03e5]
[strallc:552210] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f5bc60bb605]
[strallc:552210] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55aa5607d9e4]
[strallc:552210] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5ba4fc425b]
[strallc:552210] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5ba4fca223]
[strallc:552210] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5ba4fcc133]
[strallc:552210] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5ba4fcccf7]
[strallc:552210] [20] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55aa5607937f]
[strallc:552210] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5ba3829d90]
[strallc:552210] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5ba3829e40]
[strallc:552210] [23] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55aa56079585]
[strallc:552210] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 26 14:13 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runAugLagStressUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.49e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000144 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.58e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (0.000113 sec)
[strallc:552222] *** Process received signal ***
[strallc:552222] Signal: Floating point exception (8)
[strallc:552222] Signal code: Invalid floating point operation (7)
[strallc:552222] Failing at address: 0x7f92b6148120
[strallc:552222] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9314442520]
[strallc:552222] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f92b6148120]
[strallc:552222] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f92b60c8c1a]
[strallc:552222] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f92b61683e3]
[strallc:552222] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f92b5e64a13]
[strallc:552222] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f92b5f20ce5]
[strallc:552222] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9303eb52c3]
[strallc:552222] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9303ebe7f9]
[strallc:552222] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9303e5f628]
[strallc:552222] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9303e62c2d]
[strallc:552222] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9303e62ea9]
[strallc:552222] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9315796d23]
[strallc:552222] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9319949b0f]
[strallc:552222] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f93199593e5]
[strallc:552222] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f9340c2735d]
[strallc:552222] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9340c27585]
[strallc:552222] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55a19aae980e]
[strallc:552222] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9340bca25b]
[strallc:552222] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9340bd0223]
[strallc:552222] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9340bd2133]
[strallc:552222] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9340bd2cf7]
[strallc:552222] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55a19aad7a6f]
[strallc:552222] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9314429d90]
[strallc:552222] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9314429e40]
[strallc:552222] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55a19aad7c75]
[strallc:552222] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 26 14:13 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectrostaticsUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

[strallc:552234] *** Process received signal ***
[strallc:552234] Signal: Floating point exception (8)
[strallc:552234] Signal code: Invalid floating point operation (7)
[strallc:552234] Failing at address: 0x7f148c148120
[strallc:552234] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f14f4042520]
[strallc:552234] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f148c148120]
[strallc:552234] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f148c0c8c1a]
[strallc:552234] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f148c1683e3]
[strallc:552234] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f148be64a13]
[strallc:552234] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f148bf20ce5]
[strallc:552234] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f14b3cb52c3]
[strallc:552234] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f14b3cbe7f9]
[strallc:552234] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f14b3c5f628]
[strallc:552234] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f14b3c62c2d]
[strallc:552234] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f14b3c62ea9]
[strallc:552234] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f14f46cbd23]
[strallc:552234] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f14f4749b0f]
[strallc:552234] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f14f47593e5]
[strallc:552234] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f151670435d]
[strallc:552234] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1516704585]
[strallc:552234] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559248678b78]
[strallc:552234] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f14f53c425b]
[strallc:552234] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f14f53ca223]
[strallc:552234] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f14f53cc133]
[strallc:552234] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f14f53cccf7]
[strallc:552234] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x559248672caf]
[strallc:552234] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f14f4029d90]
[strallc:552234] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f14f4029e40]
[strallc:552234] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x559248672eb5]
[strallc:552234] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 26 14:13 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectroelasticUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.49e-06)

Running unit tests ...

[strallc:552246] *** Process received signal ***
[strallc:552246] Signal: Floating point exception (8)
[strallc:552246] Signal code: Invalid floating point operation (7)
[strallc:552246] Failing at address: 0x7f36a5348120
[strallc:552246] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f370d242520]
[strallc:552246] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f36a5348120]
[strallc:552246] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f36a52c8c1a]
[strallc:552246] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f36a53683e3]
[strallc:552246] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f36a5064a13]
[strallc:552246] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f36a5120ce5]
[strallc:552246] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f36f6eb52c3]
[strallc:552246] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f36f6ebe7f9]
[strallc:552246] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f36f6e5f628]
[strallc:552246] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f36f6e62c2d]
[strallc:552246] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f36f6e62ea9]
[strallc:552246] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f370d8cbd23]
[strallc:552246] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f370d949b0f]
[strallc:552246] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f370d9593e5]
[strallc:552246] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f372f92c35d]
[strallc:552246] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f372f92c585]
[strallc:552246] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x560b44ea1960]
[strallc:552246] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f370e5c425b]
[strallc:552246] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f370e5ca223]
[strallc:552246] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f370e5cc133]
[strallc:552246] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f370e5cccf7]
[strallc:552246] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x560b44e9e8ff]
[strallc:552246] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f370d229d90]
[strallc:552246] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f370d229e40]
[strallc:552246] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x560b44e9eb05]
[strallc:552246] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 26 14:13 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.87e-06)

Running unit tests ...

[strallc:552258] *** Process received signal ***
[strallc:552258] Signal: Floating point exception (8)
[strallc:552258] Signal code: Invalid floating point operation (7)
[strallc:552258] Failing at address: 0x7f0553d48120
[strallc:552258] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f05bbc42520]
[strallc:552258] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0553d48120]
[strallc:552258] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0553cc8c1a]
[strallc:552258] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0553d683e3]
[strallc:552258] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0553a64a13]
[strallc:552258] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0553b20ce5]
[strallc:552258] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f05a58b52c3]
[strallc:552258] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f05a58be7f9]
[strallc:552258] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f05a585f628]
[strallc:552258] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f05a5862c2d]
[strallc:552258] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f05a5862ea9]
[strallc:552258] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f05bc2cbd23]
[strallc:552258] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f05bc349b0f]
[strallc:552258] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f05bc3593e5]
[strallc:552258] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f05de388605]
[strallc:552258] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x559e69a6e7c3]
[strallc:552258] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f05bcfc425b]
[strallc:552258] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f05bcfca223]
[strallc:552258] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f05bcfcc133]
[strallc:552258] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f05bcfcccf7]
[strallc:552258] [20] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x559e69a6b4cf]
[strallc:552258] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f05bbc29d90]
[strallc:552258] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f05bbc29e40]
[strallc:552258] [23] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x559e69a6b6d5]
[strallc:552258] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 26 14:13 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.63e-06)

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
             time for copying A into supernodes:                0.000080 s
             time for numeric factorization:                    0.008298 s
             total time spent:                                  0.008378 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000034 s
             time for numeric solve:                            0.000131 s
             total time spent:                                  0.000166 s

TachoSolver: Release
====================
[Passed] (0.00962 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000716 sec)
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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Release
====================
[Passed] (0.00128 sec)
[strallc:552270] *** Process received signal ***
[strallc:552270] Signal: Floating point exception (8)
[strallc:552270] Signal code: Invalid floating point operation (7)
[strallc:552270] Failing at address: 0x7f4813748120
[strallc:552270] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4878e42520]
[strallc:552270] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4813748120]
[strallc:552270] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f48136c8c1a]
[strallc:552270] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f48137683e3]
[strallc:552270] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4813464a13]
[strallc:552270] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4813520ce5]
[strallc:552270] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f483a8b52c3]
[strallc:552270] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f483a8be7f9]
[strallc:552270] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f483a85f628]
[strallc:552270] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f483a862c2d]
[strallc:552270] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f483a862ea9]
[strallc:552270] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f487cc52d23]
[strallc:552270] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4879990b0f]
[strallc:552270] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f48799a03e5]
[strallc:552270] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f489e2c735d]
[strallc:552270] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f489e2c7585]
[strallc:552270] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5600ab4600f6]
[strallc:552270] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f487cd3125b]
[strallc:552270] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f487cd37223]
[strallc:552270] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f487cd39133]
[strallc:552270] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f487cd39cf7]
[strallc:552270] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5600ab445adf]
[strallc:552270] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4878e29d90]
[strallc:552270] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4878e29e40]
[strallc:552270] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5600ab445ce5]
[strallc:552270] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 26 14:13 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.00019 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000119 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000183 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000176 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000162 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000127 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.00012 sec)
[strallc:552282] *** Process received signal ***
[strallc:552282] Signal: Floating point exception (8)
[strallc:552282] Signal code: Invalid floating point operation (7)
[strallc:552282] Failing at address: 0x7fd139148120
[strallc:552282] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd197442520]
[strallc:552282] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd139148120]
[strallc:552282] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd1390c8c1a]
[strallc:552282] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd1391683e3]
[strallc:552282] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd138e64a13]
[strallc:552282] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd138f20ce5]
[strallc:552282] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd186eb52c3]
[strallc:552282] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd186ebe7f9]
[strallc:552282] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd186e5f628]
[strallc:552282] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd186e62c2d]
[strallc:552282] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd186e62ea9]
[strallc:552282] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd19cd05d23]
[strallc:552282] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd198749b0f]
[strallc:552282] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd1987593e5]
[strallc:552282] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd1c3b6535d]
[strallc:552282] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd1c3b65585]
[strallc:552282] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x559eb50e3e09]
[strallc:552282] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd19cdc425b]
[strallc:552282] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd19cdca223]
[strallc:552282] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd19cdcc133]
[strallc:552282] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd19cdcccf7]
[strallc:552282] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x559eb50d8e1f]
[strallc:552282] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd197429d90]
[strallc:552282] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd197429e40]
[strallc:552282] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x559eb50d9025]
[strallc:552282] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 26 14:13 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.33e-06)

Running unit tests ...

[strallc:552294] *** Process received signal ***
[strallc:552294] Signal: Floating point exception (8)
[strallc:552294] Signal code: Invalid floating point operation (7)
[strallc:552294] Failing at address: 0x7f4e5a348120
[strallc:552294] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4eb8642520]
[strallc:552294] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4e5a348120]
[strallc:552294] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4e5a2c8c1a]
[strallc:552294] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4e5a3683e3]
[strallc:552294] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4e5a064a13]
[strallc:552294] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4e5a120ce5]
[strallc:552294] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4ea80b52c3]
[strallc:552294] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4ea80be7f9]
[strallc:552294] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4ea805f628]
[strallc:552294] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4ea8062c2d]
[strallc:552294] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4ea8062ea9]
[strallc:552294] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4eb91ddd23]
[strallc:552294] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4eb9949b0f]
[strallc:552294] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4eb99593e5]
[strallc:552294] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4ee4d1335d]
[strallc:552294] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4ee4d13585]
[strallc:552294] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55a9bab35e95]
[strallc:552294] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4ebdf3125b]
[strallc:552294] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4ebdf37223]
[strallc:552294] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4ebdf39133]
[strallc:552294] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4ebdf39cf7]
[strallc:552294] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55a9bab2bfef]
[strallc:552294] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4eb8629d90]
[strallc:552294] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4eb8629e40]
[strallc:552294] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55a9bab2c1f5]
[strallc:552294] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 26 14:13 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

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
             time for copying A into supernodes:                0.000082 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000135 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000065 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000029 s

TachoSolver: Release
====================
[Passed] (0.695 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000033 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000062 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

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
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000103 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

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
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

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
             time for numeric factorization:                    0.000073 s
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
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000055 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000041 s
             time for numeric factorization:                    0.000081 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000055 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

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
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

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
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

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
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
             time for numeric factorization:                    0.000019 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000021 s
             total time spent:                                  0.000030 s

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
[Passed] (0.031 sec)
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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000033 s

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
[Passed] (0.0258 sec)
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
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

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
             total time spent:                                  0.000051 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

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
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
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
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000072 s
             total time spent:                                  0.000110 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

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
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000068 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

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
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000091 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000073 s
             total time spent:                                  0.000113 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000069 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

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
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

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
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000077 s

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
[Passed] (0.256 sec)

Total Time: 1.28 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.46 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 26 14:13 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000133 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (0.000111 sec)
[strallc:552318] *** Process received signal ***
[strallc:552318] Signal: Floating point exception (8)
[strallc:552318] Signal code: Invalid floating point operation (7)
[strallc:552318] Failing at address: 0x7f0052d48120
[strallc:552318] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f00bac42520]
[strallc:552318] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0052d48120]
[strallc:552318] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0052cc8c1a]
[strallc:552318] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0052d683e3]
[strallc:552318] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0052a64a13]
[strallc:552318] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0052b20ce5]
[strallc:552318] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f00a48b52c3]
[strallc:552318] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f00a48be7f9]
[strallc:552318] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f00a485f628]
[strallc:552318] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f00a4862c2d]
[strallc:552318] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f00a4862ea9]
[strallc:552318] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f00bc305d23]
[strallc:552318] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f00bb790b0f]
[strallc:552318] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f00bb7a03e5]
[strallc:552318] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f00dd48e35d]
[strallc:552318] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f00dd48e585]
[strallc:552318] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55e538df2e0b]
[strallc:552318] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f00bc3c425b]
[strallc:552318] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f00bc3ca223]
[strallc:552318] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f00bc3cc133]
[strallc:552318] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f00bc3cccf7]
[strallc:552318] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e538ddc2cf]
[strallc:552318] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f00bac29d90]
[strallc:552318] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f00bac29e40]
[strallc:552318] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e538ddc4d5]
[strallc:552318] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 26 14:13 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.64e-06)

Running unit tests ...

[strallc:552330] *** Process received signal ***
[strallc:552330] Signal: Floating point exception (8)
[strallc:552330] Signal code: Invalid floating point operation (7)
[strallc:552330] Failing at address: 0x7fcfcc948120
[strallc:552330] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd034842520]
[strallc:552330] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcfcc948120]
[strallc:552330] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcfcc8c8c1a]
[strallc:552330] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcfcc9683e3]
[strallc:552330] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcfcc664a13]
[strallc:552330] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcfcc720ce5]
[strallc:552330] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd01e4b52c3]
[strallc:552330] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd01e4be7f9]
[strallc:552330] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd01e45f628]
[strallc:552330] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd01e462c2d]
[strallc:552330] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd01e462ea9]
[strallc:552330] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd034ecbd23]
[strallc:552330] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd034f49b0f]
[strallc:552330] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd034f593e5]
[strallc:552330] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd056f4c35d]
[strallc:552330] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd056f4c585]
[strallc:552330] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55d602d54d01]
[strallc:552330] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd035bc425b]
[strallc:552330] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd035bca223]
[strallc:552330] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd035bcc133]
[strallc:552330] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd035bcccf7]
[strallc:552330] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55d602d3192f]
[strallc:552330] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd034829d90]
[strallc:552330] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd034829e40]
[strallc:552330] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55d602d31b35]
[strallc:552330] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 26 14:13 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 26 14:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

[strallc:552342] *** Process received signal ***
[strallc:552342] Signal: Floating point exception (8)
[strallc:552342] Signal code: Invalid floating point operation (7)
[strallc:552342] Failing at address: 0x7ff1e5b48120
[strallc:552342] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff243e42520]
[strallc:552342] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff1e5b48120]
[strallc:552342] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff1e5ac8c1a]
[strallc:552342] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff1e5b683e3]
[strallc:552342] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff1e5864a13]
[strallc:552342] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff1e5920ce5]
[strallc:552342] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff2338b52c3]
[strallc:552342] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff2338be7f9]
[strallc:552342] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff23385f628]
[strallc:552342] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff233862c2d]
[strallc:552342] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff233862ea9]
[strallc:552342] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff2496cbd23]
[strallc:552342] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff249749b0f]
[strallc:552342] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff2497593e5]
[strallc:552342] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff2706b635d]
[strallc:552342] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff2706b6585]
[strallc:552342] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55e52e7c7ad3]
[strallc:552342] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff24f5c425b]
[strallc:552342] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff24f5ca223]
[strallc:552342] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff24f5cc133]
[strallc:552342] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff24f5cccf7]
[strallc:552342] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55e52e7b61ff]
[strallc:552342] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff243e29d90]
[strallc:552342] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff243e29e40]
[strallc:552342] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55e52e7b6405]
[strallc:552342] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 26 14:14 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runTachoSolverUnitTests" start time: Nov 26 14:14 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.02e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.7413e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.71e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000076 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000128 s

ExternalInterface:: factorize time 0.000176885
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000056 s
             total time spent:                                  0.000068 s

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
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000395055
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000013 s

results after refactoring (numeric only) matrix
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
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000334706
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

ExternalInterface:: analyze time 4.8075e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.202e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000048 s

ExternalInterface:: factorize time 6.1458e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000043 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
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

tacho:: solve time (10) = 0.000373869
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000018 s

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
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000348026
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00233 sec)

Total Time: 0.00242 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 26 14:14 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMeshMapUnitTests" start time: Nov 26 14:14 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.87e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0117 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00745 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.0046 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00226 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00646 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000164 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.75e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00616 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0061 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00567 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00292 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00674 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00632 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00349 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00677 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.213 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.08 sec)

Total Time: 8.4 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.52 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Nov 26 14:14 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 26 14:14 MST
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
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000117 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (4.2e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.5e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)

Total Time: 0.000635 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 26 14:14 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 26 14:14 MST
