Start testing: Nov 26 23:50 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.68e-06)

Running unit tests ...

[strallc:2163929] *** Process received signal ***
[strallc:2163929] Signal: Floating point exception (8)
[strallc:2163929] Signal code: Invalid floating point operation (7)
[strallc:2163929] Failing at address: 0x7fcfdad48120
[strallc:2163929] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd042c42520]
[strallc:2163929] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcfdad48120]
[strallc:2163929] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcfdacc8c1a]
[strallc:2163929] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcfdad683e3]
[strallc:2163929] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcfdaa64a13]
[strallc:2163929] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcfdab20ce5]
[strallc:2163929] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd02c8b52c3]
[strallc:2163929] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd02c8be7f9]
[strallc:2163929] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd02c85f628]
[strallc:2163929] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd02c862c2d]
[strallc:2163929] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd02c862ea9]
[strallc:2163929] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd0437ddd23]
[strallc:2163929] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd043f49b0f]
[strallc:2163929] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd043f593e5]
[strallc:2163929] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd0654dd35d]
[strallc:2163929] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd0654dd585]
[strallc:2163929] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_a5e9b349_215591718createSquareMatrixEv+0xfa)[0x55cd255e694a]
[strallc:2163929] [17] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55cd255e81bd]
[strallc:2163929] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd06534d25b]
[strallc:2163929] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd065353223]
[strallc:2163929] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd065355133]
[strallc:2163929] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd065355cf7]
[strallc:2163929] [22] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55cd255b235f]
[strallc:2163929] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd042c29d90]
[strallc:2163929] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd042c29e40]
[strallc:2163929] [25] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55cd255b2565]
[strallc:2163929] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 26 23:50 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runBLASUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.31e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000196 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (7.99e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.662 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.08e-05 sec)
[strallc:2163941] *** Process received signal ***
[strallc:2163941] Signal: Floating point exception (8)
[strallc:2163941] Signal code: Invalid floating point operation (7)
[strallc:2163941] Failing at address: 0x7f83e5348120
[strallc:2163941] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8465042520]
[strallc:2163941] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f83e5348120]
[strallc:2163941] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f83e52c8c1a]
[strallc:2163941] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f83e53683e3]
[strallc:2163941] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f83e5064a13]
[strallc:2163941] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f83e5120ce5]
[strallc:2163941] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f83e7ab52c3]
[strallc:2163941] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f83e7abe7f9]
[strallc:2163941] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f83e7a5f628]
[strallc:2163941] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f83e7a62c2d]
[strallc:2163941] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f83e7a62ea9]
[strallc:2163941] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8465396d23]
[strallc:2163941] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8469f49b0f]
[strallc:2163941] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8469f593e5]
[strallc:2163941] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f847015d35d]
[strallc:2163941] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f847015d585]
[strallc:2163941] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55f61ba38da8]
[strallc:2163941] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f847010025b]
[strallc:2163941] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8470106223]
[strallc:2163941] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8470108133]
[strallc:2163941] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8470108cf7]
[strallc:2163941] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(main+0x4f)[0x55f61ba3708f]
[strallc:2163941] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8465029d90]
[strallc:2163941] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8465029e40]
[strallc:2163941] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BLASUnitTests(_start+0x25)[0x55f61ba37295]
[strallc:2163941] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 26 23:50 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectroThermalUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

[strallc:2163953] *** Process received signal ***
[strallc:2163953] Signal: Floating point exception (8)
[strallc:2163953] Signal code: Invalid floating point operation (7)
[strallc:2163953] Failing at address: 0x7f14ee748120
[strallc:2163953] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1556642520]
[strallc:2163953] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f14ee748120]
[strallc:2163953] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f14ee6c8c1a]
[strallc:2163953] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f14ee7683e3]
[strallc:2163953] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f14ee464a13]
[strallc:2163953] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f14ee520ce5]
[strallc:2163953] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f15402b52c3]
[strallc:2163953] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f15402be7f9]
[strallc:2163953] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f154025f628]
[strallc:2163953] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1540262c2d]
[strallc:2163953] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1540262ea9]
[strallc:2163953] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1556ccbd23]
[strallc:2163953] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1556d49b0f]
[strallc:2163953] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1556d593e5]
[strallc:2163953] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1578d7b35d]
[strallc:2163953] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1578d7b585]
[strallc:2163953] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x557e32e860a2]
[strallc:2163953] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f15579c425b]
[strallc:2163953] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f15579ca223]
[strallc:2163953] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f15579cc133]
[strallc:2163953] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f15579cccf7]
[strallc:2163953] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x557e32e7e2ef]
[strallc:2163953] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1556629d90]
[strallc:2163953] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1556629e40]
[strallc:2163953] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x557e32e7e4f5]
[strallc:2163953] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 26 23:50 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.06e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000337 sec)
[strallc:2163965] *** Process received signal ***
[strallc:2163965] Signal: Floating point exception (8)
[strallc:2163965] Signal code: Invalid floating point operation (7)
[strallc:2163965] Failing at address: 0x7ff240b48120
[strallc:2163965] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff2a8a42520]
[strallc:2163965] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff240b48120]
[strallc:2163965] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff240ac8c1a]
[strallc:2163965] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff240b683e3]
[strallc:2163965] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff240864a13]
[strallc:2163965] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff240920ce5]
[strallc:2163965] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff2926b52c3]
[strallc:2163965] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff2926be7f9]
[strallc:2163965] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff29265f628]
[strallc:2163965] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff292662c2d]
[strallc:2163965] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff292662ea9]
[strallc:2163965] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff2a9196d23]
[strallc:2163965] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff2a9570b0f]
[strallc:2163965] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff2a95803e5]
[strallc:2163965] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff2cb1ac35d]
[strallc:2163965] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff2cb1ac585]
[strallc:2163965] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5610637b1408]
[strallc:2163965] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff2cb14f25b]
[strallc:2163965] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff2cb155223]
[strallc:2163965] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff2cb157133]
[strallc:2163965] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff2cb157cf7]
[strallc:2163965] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5610637a88ff]
[strallc:2163965] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff2a8a29d90]
[strallc:2163965] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff2a8a29e40]
[strallc:2163965] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5610637a8b05]
[strallc:2163965] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 26 23:50 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.91e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000163 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000111 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.83e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.77e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.33e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.22e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.27e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.3e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.26e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.21e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (2.97e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000106 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.99e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.71e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.74e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.46e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.47e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.41e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.34e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.36e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)

Total Time: 0.0015 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 26 23:50 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.36e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000368 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.91e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000272 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00102 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000156 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000978 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000116 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000456 sec)

Total Time: 0.0036 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 26 23:50 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMaterialBasisUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.75e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000226 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.38e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.00015 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000115 sec)

Total Time: 0.00063 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 26 23:50 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runReadDataUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.38e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (4.86e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.52e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.68e-05 sec)
[strallc:2164013] *** Process received signal ***
[strallc:2164013] Signal: Floating point exception (8)
[strallc:2164013] Signal code: Invalid floating point operation (7)
[strallc:2164013] Failing at address: 0x7f1018d48120
[strallc:2164013] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1080c42520]
[strallc:2164013] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1018d48120]
[strallc:2164013] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1018cc8c1a]
[strallc:2164013] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1018d683e3]
[strallc:2164013] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1018a64a13]
[strallc:2164013] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1018b20ce5]
[strallc:2164013] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f106a8b52c3]
[strallc:2164013] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f106a8be7f9]
[strallc:2164013] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f106a85f628]
[strallc:2164013] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f106a862c2d]
[strallc:2164013] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f106a862ea9]
[strallc:2164013] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f10822e5d23]
[strallc:2164013] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1081790b0f]
[strallc:2164013] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f10817a03e5]
[strallc:2164013] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f10a333c35d]
[strallc:2164013] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f10a333c585]
[strallc:2164013] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55f4fce8e3c7]
[strallc:2164013] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f10823c425b]
[strallc:2164013] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f10823ca223]
[strallc:2164013] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f10823cc133]
[strallc:2164013] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f10823cccf7]
[strallc:2164013] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(main+0x4f)[0x55f4fce88eef]
[strallc:2164013] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1080c29d90]
[strallc:2164013] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1080c29e40]
[strallc:2164013] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ReadDataUnitTests(_start+0x25)[0x55f4fce890f5]
[strallc:2164013] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 26 23:50 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.24e-06)

Running unit tests ...

[strallc:2164025] *** Process received signal ***
[strallc:2164025] Signal: Floating point exception (8)
[strallc:2164025] Signal code: Invalid floating point operation (7)
[strallc:2164025] Failing at address: 0x7ffb54348120
[strallc:2164025] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffbbc242520]
[strallc:2164025] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffb54348120]
[strallc:2164025] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffb542c8c1a]
[strallc:2164025] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffb543683e3]
[strallc:2164025] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffb54064a13]
[strallc:2164025] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffb54120ce5]
[strallc:2164025] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffb7beb52c3]
[strallc:2164025] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffb7bebe7f9]
[strallc:2164025] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffb7be5f628]
[strallc:2164025] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffb7be62c2d]
[strallc:2164025] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffb7be62ea9]
[strallc:2164025] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffbbc8cbd23]
[strallc:2164025] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffbbc949b0f]
[strallc:2164025] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffbbc9593e5]
[strallc:2164025] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ffbde91c35d]
[strallc:2164025] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffbde91c585]
[strallc:2164025] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55f656665e74]
[strallc:2164025] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffbbd5c425b]
[strallc:2164025] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffbbd5ca223]
[strallc:2164025] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffbbd5cc133]
[strallc:2164025] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffbbd5cccf7]
[strallc:2164025] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55f656661eef]
[strallc:2164025] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffbbc229d90]
[strallc:2164025] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffbbc229e40]
[strallc:2164025] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55f6566620f5]
[strallc:2164025] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 26 23:50 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElementUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.66e-06)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.66e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.52e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000115 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.34e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.98e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (1.93e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.51e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.07e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.39e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.09e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.29e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.68e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000201 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000178 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.23e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.7e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.74e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.6e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.8e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000136 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (8.72e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (7.13e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.34e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.1e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.96e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.46e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.69e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (5.05e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.8e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.92e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.42e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.17e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.11e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.62e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.09e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.23e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.49e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.1e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.58e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.44e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.19e-05 sec)
[strallc:2164037] *** Process received signal ***
[strallc:2164037] Signal: Floating point exception (8)
[strallc:2164037] Signal code: Invalid floating point operation (7)
[strallc:2164037] Failing at address: 0x7ff67a548120
[strallc:2164037] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff703a42520]
[strallc:2164037] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff67a548120]
[strallc:2164037] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff67a4c8c1a]
[strallc:2164037] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff67a5683e3]
[strallc:2164037] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff67a264a13]
[strallc:2164037] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff67a320ce5]
[strallc:2164037] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff6cc0b52c3]
[strallc:2164037] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff6cc0be7f9]
[strallc:2164037] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff6cc05f628]
[strallc:2164037] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff6cc062c2d]
[strallc:2164037] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff6cc062ea9]
[strallc:2164037] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff703c92d23]
[strallc:2164037] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff704576b0f]
[strallc:2164037] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff7045863e5]
[strallc:2164037] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff704df035d]
[strallc:2164037] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff704df0585]
[strallc:2164037] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x559b2d15dcb1]
[strallc:2164037] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff704d9325b]
[strallc:2164037] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff704d99223]
[strallc:2164037] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff704d9b133]
[strallc:2164037] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff704d9bcf7]
[strallc:2164037] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(main+0x4f)[0x559b2d12298f]
[strallc:2164037] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff703a29d90]
[strallc:2164037] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff703a29e40]
[strallc:2164037] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElementUnitTests(_start+0x25)[0x559b2d122b95]
[strallc:2164037] *** End of error message ***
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
"runElementUnitTests" end time: Nov 26 23:50 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.98e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000266 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.94e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.88e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.87e-06 sec)

Total Time: 0.000421 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 26 23:50 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runTensorNormUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000318 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000172 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.000749 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 26 23:50 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (3.79e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.65e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.47e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.57e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.97e-05 sec)

Total Time: 0.000291 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 26 23:50 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermostaticUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000163 sec)
[strallc:2164085] *** Process received signal ***
[strallc:2164085] Signal: Floating point exception (8)
[strallc:2164085] Signal code: Invalid floating point operation (7)
[strallc:2164085] Failing at address: 0x7fec41948120
[strallc:2164085] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7feca9842520]
[strallc:2164085] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fec41948120]
[strallc:2164085] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fec418c8c1a]
[strallc:2164085] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fec419683e3]
[strallc:2164085] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fec41664a13]
[strallc:2164085] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fec41720ce5]
[strallc:2164085] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fec934b52c3]
[strallc:2164085] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fec934be7f9]
[strallc:2164085] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fec9345f628]
[strallc:2164085] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fec93462c2d]
[strallc:2164085] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fec93462ea9]
[strallc:2164085] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7feca9ecbd23]
[strallc:2164085] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7feca9f49b0f]
[strallc:2164085] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7feca9f593e5]
[strallc:2164085] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7feccbf3d35d]
[strallc:2164085] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7feccbf3d585]
[strallc:2164085] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f25663e488]
[strallc:2164085] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fecaabc425b]
[strallc:2164085] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fecaabca223]
[strallc:2164085] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fecaabcc133]
[strallc:2164085] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fecaabcccf7]
[strallc:2164085] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55f25662c92f]
[strallc:2164085] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7feca9829d90]
[strallc:2164085] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7feca9829e40]
[strallc:2164085] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55f25662cb35]
[strallc:2164085] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 26 23:50 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastostaticUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

[strallc:2164097] *** Process received signal ***
[strallc:2164097] Signal: Floating point exception (8)
[strallc:2164097] Signal code: Invalid floating point operation (7)
[strallc:2164097] Failing at address: 0x7f388e748120
[strallc:2164097] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f38f6642520]
[strallc:2164097] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f388e748120]
[strallc:2164097] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f388e6c8c1a]
[strallc:2164097] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f388e7683e3]
[strallc:2164097] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f388e464a13]
[strallc:2164097] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f388e520ce5]
[strallc:2164097] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f38e02b52c3]
[strallc:2164097] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f38e02be7f9]
[strallc:2164097] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f38e025f628]
[strallc:2164097] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f38e0262c2d]
[strallc:2164097] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f38e0262ea9]
[strallc:2164097] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f38f7d05d23]
[strallc:2164097] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f38f7190b0f]
[strallc:2164097] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f38f71a03e5]
[strallc:2164097] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3918eb235d]
[strallc:2164097] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3918eb2585]
[strallc:2164097] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f11e7bd1f3]
[strallc:2164097] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f38f7dc425b]
[strallc:2164097] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f38f7dca223]
[strallc:2164097] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f38f7dcc133]
[strallc:2164097] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f38f7dcccf7]
[strallc:2164097] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55f11e7ab13f]
[strallc:2164097] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f38f6629d90]
[strallc:2164097] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f38f6629e40]
[strallc:2164097] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55f11e7ab345]
[strallc:2164097] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 26 23:50 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

Running unit tests ...

[strallc:2164109] *** Process received signal ***
[strallc:2164109] Signal: Floating point exception (8)
[strallc:2164109] Signal code: Invalid floating point operation (7)
[strallc:2164109] Failing at address: 0x7f9878348120
[strallc:2164109] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f98e0242520]
[strallc:2164109] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9878348120]
[strallc:2164109] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f98782c8c1a]
[strallc:2164109] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f98783683e3]
[strallc:2164109] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9878064a13]
[strallc:2164109] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9878120ce5]
[strallc:2164109] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f98c9eb52c3]
[strallc:2164109] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f98c9ebe7f9]
[strallc:2164109] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f98c9e5f628]
[strallc:2164109] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f98c9e62c2d]
[strallc:2164109] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f98c9e62ea9]
[strallc:2164109] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f98e0dddd23]
[strallc:2164109] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f98e1549b0f]
[strallc:2164109] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f98e15593e5]
[strallc:2164109] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f9902af035d]
[strallc:2164109] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9902af0585]
[strallc:2164109] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5606d8d56863]
[strallc:2164109] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f990296025b]
[strallc:2164109] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9902966223]
[strallc:2164109] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9902968133]
[strallc:2164109] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9902968cf7]
[strallc:2164109] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5606d8d42d5f]
[strallc:2164109] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f98e0229d90]
[strallc:2164109] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f98e0229e40]
[strallc:2164109] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5606d8d42f65]
[strallc:2164109] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 26 23:50 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermoelasticUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.05e-06)

Running unit tests ...

[strallc:2164121] *** Process received signal ***
[strallc:2164121] Signal: Floating point exception (8)
[strallc:2164121] Signal code: Invalid floating point operation (7)
[strallc:2164121] Failing at address: 0x7fc9aa348120
[strallc:2164121] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fca12242520]
[strallc:2164121] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc9aa348120]
[strallc:2164121] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc9aa2c8c1a]
[strallc:2164121] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc9aa3683e3]
[strallc:2164121] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc9aa064a13]
[strallc:2164121] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc9aa120ce5]
[strallc:2164121] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc9fbeb52c3]
[strallc:2164121] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc9fbebe7f9]
[strallc:2164121] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc9fbe5f628]
[strallc:2164121] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc9fbe62c2d]
[strallc:2164121] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc9fbe62ea9]
[strallc:2164121] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fca128cbd23]
[strallc:2164121] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fca12949b0f]
[strallc:2164121] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fca129593e5]
[strallc:2164121] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fca34934605]
[strallc:2164121] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x561b2ac1f9e4]
[strallc:2164121] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fca135c425b]
[strallc:2164121] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fca135ca223]
[strallc:2164121] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fca135cc133]
[strallc:2164121] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fca135cccf7]
[strallc:2164121] [20] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x561b2ac1b37f]
[strallc:2164121] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fca12229d90]
[strallc:2164121] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fca12229e40]
[strallc:2164121] [23] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x561b2ac1b585]
[strallc:2164121] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 26 23:50 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runAugLagStressUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.12e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000144 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.15e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.67e-05 sec)
[strallc:2164133] *** Process received signal ***
[strallc:2164133] Signal: Floating point exception (8)
[strallc:2164133] Signal code: Invalid floating point operation (7)
[strallc:2164133] Failing at address: 0x7fe759f48120
[strallc:2164133] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe7b8242520]
[strallc:2164133] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe759f48120]
[strallc:2164133] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe759ec8c1a]
[strallc:2164133] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe759f683e3]
[strallc:2164133] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe759c64a13]
[strallc:2164133] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe759d20ce5]
[strallc:2164133] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe7a7cb52c3]
[strallc:2164133] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe7a7cbe7f9]
[strallc:2164133] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe7a7c5f628]
[strallc:2164133] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe7a7c62c2d]
[strallc:2164133] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe7a7c62ea9]
[strallc:2164133] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe7b9596d23]
[strallc:2164133] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe7bd749b0f]
[strallc:2164133] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe7bd7593e5]
[strallc:2164133] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe7e4a0135d]
[strallc:2164133] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe7e4a01585]
[strallc:2164133] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55de9f17080e]
[strallc:2164133] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe7e49a425b]
[strallc:2164133] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe7e49aa223]
[strallc:2164133] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe7e49ac133]
[strallc:2164133] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe7e49accf7]
[strallc:2164133] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55de9f15ea6f]
[strallc:2164133] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe7b8229d90]
[strallc:2164133] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe7b8229e40]
[strallc:2164133] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55de9f15ec75]
[strallc:2164133] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 26 23:50 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectrostaticsUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.86e-06)

Running unit tests ...

[strallc:2164145] *** Process received signal ***
[strallc:2164145] Signal: Floating point exception (8)
[strallc:2164145] Signal code: Invalid floating point operation (7)
[strallc:2164145] Failing at address: 0x7f7ef3948120
[strallc:2164145] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7f5b842520]
[strallc:2164145] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7ef3948120]
[strallc:2164145] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7ef38c8c1a]
[strallc:2164145] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7ef39683e3]
[strallc:2164145] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7ef3664a13]
[strallc:2164145] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7ef3720ce5]
[strallc:2164145] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7f454b52c3]
[strallc:2164145] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7f454be7f9]
[strallc:2164145] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7f4545f628]
[strallc:2164145] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7f45462c2d]
[strallc:2164145] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7f45462ea9]
[strallc:2164145] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7f5bf96d23]
[strallc:2164145] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7f5c390b0f]
[strallc:2164145] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7f5c3a03e5]
[strallc:2164145] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7f7dff635d]
[strallc:2164145] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7f7dff6585]
[strallc:2164145] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ef9a850b78]
[strallc:2164145] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7f7df9925b]
[strallc:2164145] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7f7df9f223]
[strallc:2164145] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7f7dfa1133]
[strallc:2164145] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7f7dfa1cf7]
[strallc:2164145] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55ef9a84acaf]
[strallc:2164145] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7f5b829d90]
[strallc:2164145] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7f5b829e40]
[strallc:2164145] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55ef9a84aeb5]
[strallc:2164145] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 26 23:50 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElectroelasticUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.22e-06)

Running unit tests ...

[strallc:2164157] *** Process received signal ***
[strallc:2164157] Signal: Floating point exception (8)
[strallc:2164157] Signal code: Invalid floating point operation (7)
[strallc:2164157] Failing at address: 0x7f972f548120
[strallc:2164157] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9797442520]
[strallc:2164157] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f972f548120]
[strallc:2164157] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f972f4c8c1a]
[strallc:2164157] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f972f5683e3]
[strallc:2164157] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f972f264a13]
[strallc:2164157] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f972f320ce5]
[strallc:2164157] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f97810b52c3]
[strallc:2164157] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f97810be7f9]
[strallc:2164157] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f978105f628]
[strallc:2164157] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9781062c2d]
[strallc:2164157] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9781062ea9]
[strallc:2164157] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9797b96d23]
[strallc:2164157] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9797f90b0f]
[strallc:2164157] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9797fa03e5]
[strallc:2164157] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f97b9bf435d]
[strallc:2164157] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f97b9bf4585]
[strallc:2164157] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55c11c5a0960]
[strallc:2164157] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f97b9b9725b]
[strallc:2164157] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f97b9b9d223]
[strallc:2164157] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f97b9b9f133]
[strallc:2164157] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f97b9b9fcf7]
[strallc:2164157] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55c11c59d8ff]
[strallc:2164157] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9797429d90]
[strallc:2164157] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9797429e40]
[strallc:2164157] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55c11c59db05]
[strallc:2164157] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 26 23:50 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

[strallc:2164169] *** Process received signal ***
[strallc:2164169] Signal: Floating point exception (8)
[strallc:2164169] Signal code: Invalid floating point operation (7)
[strallc:2164169] Failing at address: 0x7f4a63f48120
[strallc:2164169] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4acbe42520]
[strallc:2164169] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4a63f48120]
[strallc:2164169] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4a63ec8c1a]
[strallc:2164169] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4a63f683e3]
[strallc:2164169] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4a63c64a13]
[strallc:2164169] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4a63d20ce5]
[strallc:2164169] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4ab5ab52c3]
[strallc:2164169] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4ab5abe7f9]
[strallc:2164169] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4ab5a5f628]
[strallc:2164169] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4ab5a62c2d]
[strallc:2164169] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4ab5a62ea9]
[strallc:2164169] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4acc9ddd23]
[strallc:2164169] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4acd149b0f]
[strallc:2164169] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4acd1593e5]
[strallc:2164169] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f4aee6e8605]
[strallc:2164169] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x55ba4ca087c3]
[strallc:2164169] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4aee55c25b]
[strallc:2164169] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4aee562223]
[strallc:2164169] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4aee564133]
[strallc:2164169] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4aee564cf7]
[strallc:2164169] [20] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55ba4ca054cf]
[strallc:2164169] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4acbe29d90]
[strallc:2164169] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4acbe29e40]
[strallc:2164169] [23] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55ba4ca056d5]
[strallc:2164169] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 26 23:50 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 26 23:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.18e-06)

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
             time for copying A into supernodes:                0.000063 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000109 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000053 s
             total time spent:                                  0.000066 s

TachoSolver: Release
====================
[Passed] (0.000989 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000323 sec)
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
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.0005 sec)
[strallc:2164181] *** Process received signal ***
[strallc:2164181] Signal: Floating point exception (8)
[strallc:2164181] Signal code: Invalid floating point operation (7)
[strallc:2164181] Failing at address: 0x7f2c45948120
[strallc:2164181] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2cab042520]
[strallc:2164181] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2c45948120]
[strallc:2164181] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2c458c8c1a]
[strallc:2164181] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2c459683e3]
[strallc:2164181] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2c45664a13]
[strallc:2164181] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2c45720ce5]
[strallc:2164181] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2c6cab52c3]
[strallc:2164181] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2c6cabe7f9]
[strallc:2164181] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2c6ca5f628]
[strallc:2164181] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2c6ca62c2d]
[strallc:2164181] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2c6ca62ea9]
[strallc:2164181] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2cabb4cd23]
[strallc:2164181] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2cab662b0f]
[strallc:2164181] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2cab6723e5]
[strallc:2164181] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f2cd032e35d]
[strallc:2164181] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2cd032e585]
[strallc:2164181] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55dbc0aeb0f6]
[strallc:2164181] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2cabdc425b]
[strallc:2164181] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2cabdca223]
[strallc:2164181] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2cabdcc133]
[strallc:2164181] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2cabdcccf7]
[strallc:2164181] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55dbc0ad0adf]
[strallc:2164181] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2cab029d90]
[strallc:2164181] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2cab029e40]
[strallc:2164181] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55dbc0ad0ce5]
[strallc:2164181] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 26 23:51 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.41e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000187 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000123 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00018 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000184 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000168 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000129 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000121 sec)
[strallc:2164193] *** Process received signal ***
[strallc:2164193] Signal: Floating point exception (8)
[strallc:2164193] Signal code: Invalid floating point operation (7)
[strallc:2164193] Failing at address: 0x7fc669748120
[strallc:2164193] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc6c7a42520]
[strallc:2164193] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc669748120]
[strallc:2164193] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc6696c8c1a]
[strallc:2164193] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc6697683e3]
[strallc:2164193] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc669464a13]
[strallc:2164193] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc669520ce5]
[strallc:2164193] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc6b74b52c3]
[strallc:2164193] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc6b74be7f9]
[strallc:2164193] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc6b745f628]
[strallc:2164193] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc6b7462c2d]
[strallc:2164193] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc6b7462ea9]
[strallc:2164193] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc6ccf96d23]
[strallc:2164193] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc6cd329b0f]
[strallc:2164193] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc6cd3393e5]
[strallc:2164193] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc6f423b35d]
[strallc:2164193] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc6f423b585]
[strallc:2164193] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x564a4e424e09]
[strallc:2164193] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc6d31c425b]
[strallc:2164193] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc6d31ca223]
[strallc:2164193] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc6d31cc133]
[strallc:2164193] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc6d31cccf7]
[strallc:2164193] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x564a4e419e1f]
[strallc:2164193] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc6c7a29d90]
[strallc:2164193] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc6c7a29e40]
[strallc:2164193] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x564a4e41a025]
[strallc:2164193] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 26 23:51 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.68e-06)

Running unit tests ...

[strallc:2164205] *** Process received signal ***
[strallc:2164205] Signal: Floating point exception (8)
[strallc:2164205] Signal code: Invalid floating point operation (7)
[strallc:2164205] Failing at address: 0x7f3ef4548120
[strallc:2164205] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3f52842520]
[strallc:2164205] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3ef4548120]
[strallc:2164205] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3ef44c8c1a]
[strallc:2164205] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3ef45683e3]
[strallc:2164205] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3ef4264a13]
[strallc:2164205] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3ef4320ce5]
[strallc:2164205] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3f422b52c3]
[strallc:2164205] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3f422be7f9]
[strallc:2164205] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3f4225f628]
[strallc:2164205] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3f42262c2d]
[strallc:2164205] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3f42262ea9]
[strallc:2164205] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3f58105d23]
[strallc:2164205] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3f53b49b0f]
[strallc:2164205] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3f53b593e5]
[strallc:2164205] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f3f7efac35d]
[strallc:2164205] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3f7efac585]
[strallc:2164205] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x563ad2853e95]
[strallc:2164205] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3f581c425b]
[strallc:2164205] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3f581ca223]
[strallc:2164205] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3f581cc133]
[strallc:2164205] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3f581cccf7]
[strallc:2164205] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x563ad2849fef]
[strallc:2164205] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3f52829d90]
[strallc:2164205] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3f52829e40]
[strallc:2164205] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x563ad284a1f5]
[strallc:2164205] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 26 23:51 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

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
             time for copying A into supernodes:                0.000069 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000122 s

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
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000029 s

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
[Passed] (0.0256 sec)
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
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000106 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000063 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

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
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000074 s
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
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000090 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000107 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000063 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000116 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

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
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000064 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000079 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000068 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000033 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000100 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000056 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000078 s
             total time spent:                                  0.000117 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000047 s
             total time spent:                                  0.000064 s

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
[Passed] (0.273 sec)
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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000026 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000039 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000029 s

TachoSolver: Release
====================
[Passed] (0.0352 sec)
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
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000035 s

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
[Passed] (0.0264 sec)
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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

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
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000059 s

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
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000057 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000082 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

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
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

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
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000060 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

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
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000081 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000097 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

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
[Passed] (0.248 sec)

Total Time: 1.3 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.51 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 26 23:51 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.38e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000143 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.64e-05 sec)
[strallc:2164229] *** Process received signal ***
[strallc:2164229] Signal: Floating point exception (8)
[strallc:2164229] Signal code: Invalid floating point operation (7)
[strallc:2164229] Failing at address: 0x7ff493348120
[strallc:2164229] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff4fb242520]
[strallc:2164229] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff493348120]
[strallc:2164229] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff4932c8c1a]
[strallc:2164229] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff4933683e3]
[strallc:2164229] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff493064a13]
[strallc:2164229] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff493120ce5]
[strallc:2164229] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff4e4eb52c3]
[strallc:2164229] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff4e4ebe7f9]
[strallc:2164229] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff4e4e5f628]
[strallc:2164229] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff4e4e62c2d]
[strallc:2164229] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff4e4e62ea9]
[strallc:2164229] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff4fb996d23]
[strallc:2164229] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff4fbd90b0f]
[strallc:2164229] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff4fbda03e5]
[strallc:2164229] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff51da1535d]
[strallc:2164229] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff51da15585]
[strallc:2164229] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x563df1d8ce0b]
[strallc:2164229] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff51d9b825b]
[strallc:2164229] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff51d9be223]
[strallc:2164229] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff51d9c0133]
[strallc:2164229] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff51d9c0cf7]
[strallc:2164229] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x563df1d762cf]
[strallc:2164229] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff4fb229d90]
[strallc:2164229] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff4fb229e40]
[strallc:2164229] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x563df1d764d5]
[strallc:2164229] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 26 23:51 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.52e-06)

Running unit tests ...

[strallc:2164241] *** Process received signal ***
[strallc:2164241] Signal: Floating point exception (8)
[strallc:2164241] Signal code: Invalid floating point operation (7)
[strallc:2164241] Failing at address: 0x7fdb57948120
[strallc:2164241] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdbbf842520]
[strallc:2164241] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdb57948120]
[strallc:2164241] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdb578c8c1a]
[strallc:2164241] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdb579683e3]
[strallc:2164241] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdb57664a13]
[strallc:2164241] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdb57720ce5]
[strallc:2164241] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdba94b52c3]
[strallc:2164241] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdba94be7f9]
[strallc:2164241] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdba945f628]
[strallc:2164241] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdba9462c2d]
[strallc:2164241] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdba9462ea9]
[strallc:2164241] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdbc0ee0d23]
[strallc:2164241] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdbc0390b0f]
[strallc:2164241] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdbc03a03e5]
[strallc:2164241] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fdbe205d35d]
[strallc:2164241] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdbe205d585]
[strallc:2164241] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55e1cbca0d01]
[strallc:2164241] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdbc0fc425b]
[strallc:2164241] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdbc0fca223]
[strallc:2164241] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdbc0fcc133]
[strallc:2164241] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdbc0fcccf7]
[strallc:2164241] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e1cbc7d92f]
[strallc:2164241] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdbbf829d90]
[strallc:2164241] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdbbf829e40]
[strallc:2164241] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e1cbc7db35]
[strallc:2164241] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 26 23:51 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:2164253] *** Process received signal ***
[strallc:2164253] Signal: Floating point exception (8)
[strallc:2164253] Signal code: Invalid floating point operation (7)
[strallc:2164253] Failing at address: 0x7f40d6d48120
[strallc:2164253] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4135042520]
[strallc:2164253] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f40d6d48120]
[strallc:2164253] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f40d6cc8c1a]
[strallc:2164253] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f40d6d683e3]
[strallc:2164253] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f40d6a64a13]
[strallc:2164253] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-nbtor4lrnybu7ku6ha6grtr7igytstgk/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f40d6b20ce5]
[strallc:2164253] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4124ab52c3]
[strallc:2164253] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4124abe7f9]
[strallc:2164253] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4124a5f628]
[strallc:2164253] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4124a62c2d]
[strallc:2164253] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-grxnp4qu3den2xrdvxobd446getqv2qj/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4124a62ea9]
[strallc:2164253] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4136396d23]
[strallc:2164253] [12] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f413a549b0f]
[strallc:2164253] [13] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f413a5593e5]
[strallc:2164253] [14] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f41617d635d]
[strallc:2164253] [15] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f41617d6585]
[strallc:2164253] [16] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55b786f48ad3]
[strallc:2164253] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f416177925b]
[strallc:2164253] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f416177f223]
[strallc:2164253] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4161781133]
[strallc:2164253] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2wfzpklli4m6saudsmsdy23hpucxuc2i/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4161781cf7]
[strallc:2164253] [21] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55b786f371ff]
[strallc:2164253] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4135029d90]
[strallc:2164253] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4135029e40]
[strallc:2164253] [24] /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55b786f37405]
[strallc:2164253] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 26 23:51 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runTachoSolverUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.39e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 9.6619e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.873e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000079 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000131 s

ExternalInterface:: factorize time 0.000162839
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000058 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000023 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000023 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000439432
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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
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
             time for extra work e.g.,copy rhs:                 0.000008 s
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
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000356634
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

ExternalInterface:: analyze time 5.031e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.474e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000051 s

ExternalInterface:: factorize time 6.2603e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000044 s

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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000015 s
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
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

tacho:: solve time (10) = 0.000408272
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000021 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000025 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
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
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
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
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000024 s

tacho:: solve time (10) = 0.000373732
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.0025 sec)

Total Time: 0.00261 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 26 23:51 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests
"runMeshMapUnitTests" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.01e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0116 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00747 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00467 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00219 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00653 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000176 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (0.000102 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00615 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00609 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00561 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00294 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00675 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00628 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.0035 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00672 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.216 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.09 sec)

Total Time: 8.42 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.54 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Nov 26 23:51 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-yeb5vr3/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 26 23:51 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (8e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000113 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000607 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 26 23:51 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 26 23:51 MST
