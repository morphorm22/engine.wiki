Start testing: Nov 30 06:24 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 30 06:24 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.32e-06)

Running unit tests ...

[strallc:1349401] *** Process received signal ***
[strallc:1349401] Signal: Floating point exception (8)
[strallc:1349401] Signal code: Invalid floating point operation (7)
[strallc:1349401] Failing at address: 0x7f2f1f748120
[strallc:1349401] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2f87642520]
[strallc:1349401] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2f1f748120]
[strallc:1349401] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2f1f6c8c1a]
[strallc:1349401] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2f1f7683e3]
[strallc:1349401] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2f1f464a13]
[strallc:1349401] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2f1f520ce5]
[strallc:1349401] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2f712b52c3]
[strallc:1349401] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2f712be7f9]
[strallc:1349401] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2f7125f628]
[strallc:1349401] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2f71262c2d]
[strallc:1349401] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2f71262ea9]
[strallc:1349401] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2f87ccbd23]
[strallc:1349401] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2f87d49b0f]
[strallc:1349401] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2f87d593e5]
[strallc:1349401] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f2fa9d8235d]
[strallc:1349401] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2fa9d82585]
[strallc:1349401] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_43360ae5_134138718createSquareMatrixEv+0xfa)[0x5638bb7f994a]
[strallc:1349401] [17] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5638bb7fb1bd]
[strallc:1349401] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2f889c425b]
[strallc:1349401] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2f889ca223]
[strallc:1349401] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2f889cc133]
[strallc:1349401] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2f889cccf7]
[strallc:1349401] [22] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5638bb7c535f]
[strallc:1349401] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2f87629d90]
[strallc:1349401] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2f87629e40]
[strallc:1349401] [25] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5638bb7c5565]
[strallc:1349401] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 30 06:24 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runBLASUnitTests" start time: Nov 30 06:24 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.81e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000192 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.17e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.662 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.29e-05 sec)
[strallc:1349413] *** Process received signal ***
[strallc:1349413] Signal: Floating point exception (8)
[strallc:1349413] Signal code: Invalid floating point operation (7)
[strallc:1349413] Failing at address: 0x7f4170f48120
[strallc:1349413] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f41f0c42520]
[strallc:1349413] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4170f48120]
[strallc:1349413] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4170ec8c1a]
[strallc:1349413] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4170f683e3]
[strallc:1349413] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4170c64a13]
[strallc:1349413] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4170d20ce5]
[strallc:1349413] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f41736b52c3]
[strallc:1349413] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f41736be7f9]
[strallc:1349413] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f417365f628]
[strallc:1349413] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4173662c2d]
[strallc:1349413] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4173662ea9]
[strallc:1349413] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f41f1270d23]
[strallc:1349413] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f41f1790b0f]
[strallc:1349413] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f41f17a03e5]
[strallc:1349413] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f41fbcb835d]
[strallc:1349413] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f41fbcb8585]
[strallc:1349413] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55ee46eedda8]
[strallc:1349413] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f41f5fc425b]
[strallc:1349413] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f41f5fca223]
[strallc:1349413] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f41f5fcc133]
[strallc:1349413] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f41f5fcccf7]
[strallc:1349413] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests(main+0x4f)[0x55ee46eec08f]
[strallc:1349413] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f41f0c29d90]
[strallc:1349413] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f41f0c29e40]
[strallc:1349413] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests(_start+0x25)[0x55ee46eec295]
[strallc:1349413] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.78 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Nov 30 06:24 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElectroThermalUnitTests" start time: Nov 30 06:24 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.37e-06)

Running unit tests ...

[strallc:1349425] *** Process received signal ***
[strallc:1349425] Signal: Floating point exception (8)
[strallc:1349425] Signal code: Invalid floating point operation (7)
[strallc:1349425] Failing at address: 0x7fc4d7148120
[strallc:1349425] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc53f042520]
[strallc:1349425] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc4d7148120]
[strallc:1349425] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc4d70c8c1a]
[strallc:1349425] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc4d71683e3]
[strallc:1349425] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc4d6e64a13]
[strallc:1349425] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc4d6f20ce5]
[strallc:1349425] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc528cb52c3]
[strallc:1349425] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc528cbe7f9]
[strallc:1349425] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc528c5f628]
[strallc:1349425] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc528c62c2d]
[strallc:1349425] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc528c62ea9]
[strallc:1349425] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc53f6cbd23]
[strallc:1349425] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc53f749b0f]
[strallc:1349425] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc53f7593e5]
[strallc:1349425] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc56175b35d]
[strallc:1349425] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc56175b585]
[strallc:1349425] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55f46d4b90a2]
[strallc:1349425] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc5403c425b]
[strallc:1349425] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc5403ca223]
[strallc:1349425] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc5403cc133]
[strallc:1349425] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc5403cccf7]
[strallc:1349425] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55f46d4b12ef]
[strallc:1349425] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc53f029d90]
[strallc:1349425] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc53f029e40]
[strallc:1349425] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55f46d4b14f5]
[strallc:1349425] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 30 06:25 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.52e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000316 sec)
[strallc:1349437] *** Process received signal ***
[strallc:1349437] Signal: Floating point exception (8)
[strallc:1349437] Signal code: Invalid floating point operation (7)
[strallc:1349437] Failing at address: 0x7f5835b48120
[strallc:1349437] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f589da42520]
[strallc:1349437] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5835b48120]
[strallc:1349437] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5835ac8c1a]
[strallc:1349437] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5835b683e3]
[strallc:1349437] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5835864a13]
[strallc:1349437] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5835920ce5]
[strallc:1349437] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f58876b52c3]
[strallc:1349437] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f58876be7f9]
[strallc:1349437] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f588765f628]
[strallc:1349437] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5887662c2d]
[strallc:1349437] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5887662ea9]
[strallc:1349437] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f589e0cbd23]
[strallc:1349437] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f589e149b0f]
[strallc:1349437] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f589e1593e5]
[strallc:1349437] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f58c019335d]
[strallc:1349437] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f58c0193585]
[strallc:1349437] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55560e7ec408]
[strallc:1349437] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f589edc425b]
[strallc:1349437] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f589edca223]
[strallc:1349437] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f589edcc133]
[strallc:1349437] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f589edcccf7]
[strallc:1349437] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55560e7e38ff]
[strallc:1349437] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f589da29d90]
[strallc:1349437] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f589da29e40]
[strallc:1349437] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55560e7e3b05]
[strallc:1349437] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 30 06:25 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.5e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000165 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000111 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.86e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.71e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.21e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.21e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.33e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.22e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.17e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000107 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.11e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.58e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.46e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.37e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.18e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.41e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.39e-05 sec)

Total Time: 0.0015 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 30 06:25 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.25e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000361 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.39e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000245 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00103 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000161 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000996 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000116 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000432 sec)

Total Time: 0.00357 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 30 06:25 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runMaterialBasisUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000225 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.45e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000151 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000115 sec)

Total Time: 0.000629 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 30 06:25 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runReadDataUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.13e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (4.97e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.75e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.66e-05 sec)
[strallc:1349487] *** Process received signal ***
[strallc:1349487] Signal: Floating point exception (8)
[strallc:1349487] Signal code: Invalid floating point operation (7)
[strallc:1349487] Failing at address: 0x7f33d7d48120
[strallc:1349487] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f343fc42520]
[strallc:1349487] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f33d7d48120]
[strallc:1349487] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f33d7cc8c1a]
[strallc:1349487] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f33d7d683e3]
[strallc:1349487] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f33d7a64a13]
[strallc:1349487] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f33d7b20ce5]
[strallc:1349487] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f34298b52c3]
[strallc:1349487] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f34298be7f9]
[strallc:1349487] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f342985f628]
[strallc:1349487] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3429862c2d]
[strallc:1349487] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3429862ea9]
[strallc:1349487] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f34407ddd23]
[strallc:1349487] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3440f49b0f]
[strallc:1349487] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3440f593e5]
[strallc:1349487] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f346242d35d]
[strallc:1349487] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f346242d585]
[strallc:1349487] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x561d820833c7]
[strallc:1349487] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f34623d025b]
[strallc:1349487] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f34623d6223]
[strallc:1349487] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f34623d8133]
[strallc:1349487] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f34623d8cf7]
[strallc:1349487] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests(main+0x4f)[0x561d8207deef]
[strallc:1349487] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f343fc29d90]
[strallc:1349487] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f343fc29e40]
[strallc:1349487] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests(_start+0x25)[0x561d8207e0f5]
[strallc:1349487] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 30 06:25 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[strallc:1349499] *** Process received signal ***
[strallc:1349499] Signal: Floating point exception (8)
[strallc:1349499] Signal code: Invalid floating point operation (7)
[strallc:1349499] Failing at address: 0x7f08b3d48120
[strallc:1349499] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f091bc42520]
[strallc:1349499] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f08b3d48120]
[strallc:1349499] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f08b3cc8c1a]
[strallc:1349499] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f08b3d683e3]
[strallc:1349499] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f08b3a64a13]
[strallc:1349499] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f08b3b20ce5]
[strallc:1349499] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f08db8b52c3]
[strallc:1349499] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f08db8be7f9]
[strallc:1349499] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f08db85f628]
[strallc:1349499] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f08db862c2d]
[strallc:1349499] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f08db862ea9]
[strallc:1349499] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f091c2cbd23]
[strallc:1349499] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f091c349b0f]
[strallc:1349499] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f091c3593e5]
[strallc:1349499] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f093e30435d]
[strallc:1349499] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f093e304585]
[strallc:1349499] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55c85e6d6e74]
[strallc:1349499] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f091cfc425b]
[strallc:1349499] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f091cfca223]
[strallc:1349499] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f091cfcc133]
[strallc:1349499] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f091cfcccf7]
[strallc:1349499] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55c85e6d2eef]
[strallc:1349499] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f091bc29d90]
[strallc:1349499] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f091bc29e40]
[strallc:1349499] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55c85e6d30f5]
[strallc:1349499] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 30 06:25 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElementUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.04e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.98e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (6.44e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000106 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (6e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.04e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.04e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.78e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.99e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.48e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.13e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.17e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.97e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.09e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.0002 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000179 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.24e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.87e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.47e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.58e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.93e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.76e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.65e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.3e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.18e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.86e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.45e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.67e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.91e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.9e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.84e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.36e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.26e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.11e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.46e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.15e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.07e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.39e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.25e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.7e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.33e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.04e-05 sec)
[strallc:1349511] *** Process received signal ***
[strallc:1349511] Signal: Floating point exception (8)
[strallc:1349511] Signal code: Invalid floating point operation (7)
[strallc:1349511] Failing at address: 0x7fe705948120
[strallc:1349511] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe78ee42520]
[strallc:1349511] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe705948120]
[strallc:1349511] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe7058c8c1a]
[strallc:1349511] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe7059683e3]
[strallc:1349511] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe705664a13]
[strallc:1349511] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe705720ce5]
[strallc:1349511] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe72d0b52c3]
[strallc:1349511] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe72d0be7f9]
[strallc:1349511] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe72d05f628]
[strallc:1349511] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe72d062c2d]
[strallc:1349511] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe72d062ea9]
[strallc:1349511] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe78f070d23]
[strallc:1349511] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe78f462b0f]
[strallc:1349511] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe78f4723e5]
[strallc:1349511] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe79004535d]
[strallc:1349511] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe790045585]
[strallc:1349511] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55d02e5b1cb1]
[strallc:1349511] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe78fbc425b]
[strallc:1349511] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe78fbca223]
[strallc:1349511] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe78fbcc133]
[strallc:1349511] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe78fbcccf7]
[strallc:1349511] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests(main+0x4f)[0x55d02e57698f]
[strallc:1349511] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe78ee29d90]
[strallc:1349511] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe78ee29e40]
[strallc:1349511] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests(_start+0x25)[0x55d02e576b95]
[strallc:1349511] *** End of error message ***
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
"runElementUnitTests" end time: Nov 30 06:25 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000299 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.08e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.94e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.86e-06 sec)

Total Time: 0.000455 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 30 06:25 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runTensorNormUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.87e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000325 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.00017 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000154 sec)

Total Time: 0.000736 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 30 06:25 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (3.96e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.72e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.5e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.44e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.4e-05 sec)

Total Time: 0.000315 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 30 06:25 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runThermostaticUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.16e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000139 sec)
[strallc:1349559] *** Process received signal ***
[strallc:1349559] Signal: Floating point exception (8)
[strallc:1349559] Signal code: Invalid floating point operation (7)
[strallc:1349559] Failing at address: 0x7f204b948120
[strallc:1349559] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f20b3842520]
[strallc:1349559] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f204b948120]
[strallc:1349559] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f204b8c8c1a]
[strallc:1349559] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f204b9683e3]
[strallc:1349559] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f204b664a13]
[strallc:1349559] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f204b720ce5]
[strallc:1349559] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f209d4b52c3]
[strallc:1349559] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f209d4be7f9]
[strallc:1349559] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f209d45f628]
[strallc:1349559] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f209d462c2d]
[strallc:1349559] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f209d462ea9]
[strallc:1349559] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f20b4f05d23]
[strallc:1349559] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f20b4390b0f]
[strallc:1349559] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f20b43a03e5]
[strallc:1349559] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f20d608735d]
[strallc:1349559] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f20d6087585]
[strallc:1349559] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e90a4fd488]
[strallc:1349559] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f20b4fc425b]
[strallc:1349559] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f20b4fca223]
[strallc:1349559] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f20b4fcc133]
[strallc:1349559] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f20b4fcccf7]
[strallc:1349559] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55e90a4eb92f]
[strallc:1349559] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f20b3829d90]
[strallc:1349559] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f20b3829e40]
[strallc:1349559] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55e90a4ebb35]
[strallc:1349559] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 30 06:25 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElastostaticUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.79e-06)

Running unit tests ...

[strallc:1349571] *** Process received signal ***
[strallc:1349571] Signal: Floating point exception (8)
[strallc:1349571] Signal code: Invalid floating point operation (7)
[strallc:1349571] Failing at address: 0x7fee02948120
[strallc:1349571] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fee6a842520]
[strallc:1349571] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fee02948120]
[strallc:1349571] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fee028c8c1a]
[strallc:1349571] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fee029683e3]
[strallc:1349571] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fee02664a13]
[strallc:1349571] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fee02720ce5]
[strallc:1349571] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fee544b52c3]
[strallc:1349571] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fee544be7f9]
[strallc:1349571] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fee5445f628]
[strallc:1349571] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fee54462c2d]
[strallc:1349571] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fee54462ea9]
[strallc:1349571] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fee6bee5d23]
[strallc:1349571] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fee6b390b0f]
[strallc:1349571] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fee6b3a03e5]
[strallc:1349571] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fee8d06735d]
[strallc:1349571] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fee8d067585]
[strallc:1349571] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x564d7b19d1f3]
[strallc:1349571] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fee6bfc425b]
[strallc:1349571] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fee6bfca223]
[strallc:1349571] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fee6bfcc133]
[strallc:1349571] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fee6bfcccf7]
[strallc:1349571] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests(main+0x4f)[0x564d7b18b13f]
[strallc:1349571] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fee6a829d90]
[strallc:1349571] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fee6a829e40]
[strallc:1349571] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests(_start+0x25)[0x564d7b18b345]
[strallc:1349571] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 30 06:25 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

[strallc:1349583] *** Process received signal ***
[strallc:1349583] Signal: Floating point exception (8)
[strallc:1349583] Signal code: Invalid floating point operation (7)
[strallc:1349583] Failing at address: 0x7fe329548120
[strallc:1349583] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe391442520]
[strallc:1349583] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe329548120]
[strallc:1349583] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe3294c8c1a]
[strallc:1349583] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe3295683e3]
[strallc:1349583] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe329264a13]
[strallc:1349583] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe329320ce5]
[strallc:1349583] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe37b0b52c3]
[strallc:1349583] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe37b0be7f9]
[strallc:1349583] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe37b05f628]
[strallc:1349583] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe37b062c2d]
[strallc:1349583] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe37b062ea9]
[strallc:1349583] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe392ac6d23]
[strallc:1349583] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe391f90b0f]
[strallc:1349583] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe391fa03e5]
[strallc:1349583] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe3b3c4e35d]
[strallc:1349583] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe3b3c4e585]
[strallc:1349583] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55d653b1d863]
[strallc:1349583] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe392bc425b]
[strallc:1349583] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe392bca223]
[strallc:1349583] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe392bcc133]
[strallc:1349583] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe392bcccf7]
[strallc:1349583] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55d653b09d5f]
[strallc:1349583] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe391429d90]
[strallc:1349583] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe391429e40]
[strallc:1349583] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55d653b09f65]
[strallc:1349583] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 30 06:25 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runThermoelasticUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.54e-06)

Running unit tests ...

[strallc:1349595] *** Process received signal ***
[strallc:1349595] Signal: Floating point exception (8)
[strallc:1349595] Signal code: Invalid floating point operation (7)
[strallc:1349595] Failing at address: 0x7f50ba748120
[strallc:1349595] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5122642520]
[strallc:1349595] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f50ba748120]
[strallc:1349595] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f50ba6c8c1a]
[strallc:1349595] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f50ba7683e3]
[strallc:1349595] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f50ba464a13]
[strallc:1349595] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f50ba520ce5]
[strallc:1349595] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f510c2b52c3]
[strallc:1349595] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f510c2be7f9]
[strallc:1349595] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f510c25f628]
[strallc:1349595] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f510c262c2d]
[strallc:1349595] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f510c262ea9]
[strallc:1349595] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5123d05d23]
[strallc:1349595] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5123190b0f]
[strallc:1349595] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f51231a03e5]
[strallc:1349595] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f5144eb4605]
[strallc:1349595] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55a6522379e4]
[strallc:1349595] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5123dc425b]
[strallc:1349595] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5123dca223]
[strallc:1349595] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5123dcc133]
[strallc:1349595] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5123dcccf7]
[strallc:1349595] [20] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55a65223337f]
[strallc:1349595] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5122629d90]
[strallc:1349595] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5122629e40]
[strallc:1349595] [23] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55a652233585]
[strallc:1349595] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 30 06:25 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runAugLagStressUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.74e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000144 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.23e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.77e-05 sec)
[strallc:1349607] *** Process received signal ***
[strallc:1349607] Signal: Floating point exception (8)
[strallc:1349607] Signal code: Invalid floating point operation (7)
[strallc:1349607] Failing at address: 0x7fac5a748120
[strallc:1349607] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7facb8a42520]
[strallc:1349607] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fac5a748120]
[strallc:1349607] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fac5a6c8c1a]
[strallc:1349607] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fac5a7683e3]
[strallc:1349607] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fac5a464a13]
[strallc:1349607] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fac5a520ce5]
[strallc:1349607] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7faca84b52c3]
[strallc:1349607] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7faca84be7f9]
[strallc:1349607] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7faca845f628]
[strallc:1349607] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7faca8462c2d]
[strallc:1349607] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7faca8462ea9]
[strallc:1349607] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7facbe305d23]
[strallc:1349607] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7facb9d49b0f]
[strallc:1349607] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7facb9d593e5]
[strallc:1349607] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7face510835d]
[strallc:1349607] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7face5108585]
[strallc:1349607] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x556ce8e5980e]
[strallc:1349607] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7facbe3c425b]
[strallc:1349607] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7facbe3ca223]
[strallc:1349607] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7facbe3cc133]
[strallc:1349607] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7facbe3cccf7]
[strallc:1349607] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests(main+0x4f)[0x556ce8e47a6f]
[strallc:1349607] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7facb8a29d90]
[strallc:1349607] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7facb8a29e40]
[strallc:1349607] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests(_start+0x25)[0x556ce8e47c75]
[strallc:1349607] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 30 06:25 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElectrostaticsUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.27e-06)

Running unit tests ...

[strallc:1349619] *** Process received signal ***
[strallc:1349619] Signal: Floating point exception (8)
[strallc:1349619] Signal code: Invalid floating point operation (7)
[strallc:1349619] Failing at address: 0x7f11a9348120
[strallc:1349619] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1211242520]
[strallc:1349619] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f11a9348120]
[strallc:1349619] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f11a92c8c1a]
[strallc:1349619] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f11a93683e3]
[strallc:1349619] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f11a9064a13]
[strallc:1349619] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f11a9120ce5]
[strallc:1349619] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f11faeb52c3]
[strallc:1349619] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f11faebe7f9]
[strallc:1349619] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f11fae5f628]
[strallc:1349619] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f11fae62c2d]
[strallc:1349619] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f11fae62ea9]
[strallc:1349619] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f12118cbd23]
[strallc:1349619] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1211949b0f]
[strallc:1349619] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f12119593e5]
[strallc:1349619] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f123393535d]
[strallc:1349619] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1233935585]
[strallc:1349619] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55833cd53b78]
[strallc:1349619] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f12125c425b]
[strallc:1349619] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f12125ca223]
[strallc:1349619] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f12125cc133]
[strallc:1349619] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f12125cccf7]
[strallc:1349619] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55833cd4dcaf]
[strallc:1349619] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1211229d90]
[strallc:1349619] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1211229e40]
[strallc:1349619] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55833cd4deb5]
[strallc:1349619] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 30 06:25 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElectroelasticUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.01e-06)

Running unit tests ...

[strallc:1349631] *** Process received signal ***
[strallc:1349631] Signal: Floating point exception (8)
[strallc:1349631] Signal code: Invalid floating point operation (7)
[strallc:1349631] Failing at address: 0x7f1477548120
[strallc:1349631] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f14df442520]
[strallc:1349631] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1477548120]
[strallc:1349631] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f14774c8c1a]
[strallc:1349631] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f14775683e3]
[strallc:1349631] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1477264a13]
[strallc:1349631] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1477320ce5]
[strallc:1349631] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f14c90b52c3]
[strallc:1349631] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f14c90be7f9]
[strallc:1349631] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f14c905f628]
[strallc:1349631] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f14c9062c2d]
[strallc:1349631] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f14c9062ea9]
[strallc:1349631] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f14dfacbd23]
[strallc:1349631] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f14dfb49b0f]
[strallc:1349631] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f14dfb593e5]
[strallc:1349631] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1501b7d35d]
[strallc:1349631] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1501b7d585]
[strallc:1349631] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55f7f5e73960]
[strallc:1349631] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f14e07c425b]
[strallc:1349631] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f14e07ca223]
[strallc:1349631] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f14e07cc133]
[strallc:1349631] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f14e07cccf7]
[strallc:1349631] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55f7f5e708ff]
[strallc:1349631] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f14df429d90]
[strallc:1349631] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f14df429e40]
[strallc:1349631] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55f7f5e70b05]
[strallc:1349631] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 30 06:25 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.82e-06)

Running unit tests ...

[strallc:1349643] *** Process received signal ***
[strallc:1349643] Signal: Floating point exception (8)
[strallc:1349643] Signal code: Invalid floating point operation (7)
[strallc:1349643] Failing at address: 0x7f44a4948120
[strallc:1349643] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f450c842520]
[strallc:1349643] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f44a4948120]
[strallc:1349643] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f44a48c8c1a]
[strallc:1349643] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f44a49683e3]
[strallc:1349643] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f44a4664a13]
[strallc:1349643] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f44a4720ce5]
[strallc:1349643] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f44f64b52c3]
[strallc:1349643] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f44f64be7f9]
[strallc:1349643] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f44f645f628]
[strallc:1349643] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f44f6462c2d]
[strallc:1349643] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f44f6462ea9]
[strallc:1349643] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f450df05d23]
[strallc:1349643] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f450d390b0f]
[strallc:1349643] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f450d3a03e5]
[strallc:1349643] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f452f0bc605]
[strallc:1349643] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x5641d2e3f7c3]
[strallc:1349643] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f450dfc425b]
[strallc:1349643] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f450dfca223]
[strallc:1349643] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f450dfcc133]
[strallc:1349643] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f450dfcccf7]
[strallc:1349643] [20] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5641d2e3c4cf]
[strallc:1349643] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f450c829d90]
[strallc:1349643] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f450c829e40]
[strallc:1349643] [23] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5641d2e3c6d5]
[strallc:1349643] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 30 06:25 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.21e-06)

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
             time for copying A into supernodes:                0.000067 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000076 s
             total time spent:                                  0.000090 s

TachoSolver: Release
====================
[Passed] (0.00103 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000328 sec)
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
             total time spent:                                  0.000016 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000021 s
             total time spent:                                  0.000033 s

TachoSolver: Release
====================
[Passed] (0.000547 sec)
[strallc:1349655] *** Process received signal ***
[strallc:1349655] Signal: Floating point exception (8)
[strallc:1349655] Signal code: Invalid floating point operation (7)
[strallc:1349655] Failing at address: 0x7f9749d48120
[strallc:1349655] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f97af442520]
[strallc:1349655] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9749d48120]
[strallc:1349655] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9749cc8c1a]
[strallc:1349655] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9749d683e3]
[strallc:1349655] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9749a64a13]
[strallc:1349655] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9749b20ce5]
[strallc:1349655] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9770eb52c3]
[strallc:1349655] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9770ebe7f9]
[strallc:1349655] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9770e5f628]
[strallc:1349655] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9770e62c2d]
[strallc:1349655] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9770e62ea9]
[strallc:1349655] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f97afacbd23]
[strallc:1349655] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f97afb49b0f]
[strallc:1349655] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f97afb593e5]
[strallc:1349655] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f97d481035d]
[strallc:1349655] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f97d4810585]
[strallc:1349655] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55f9cf4520f6]
[strallc:1349655] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f97b07c425b]
[strallc:1349655] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f97b07ca223]
[strallc:1349655] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f97b07cc133]
[strallc:1349655] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f97b07cccf7]
[strallc:1349655] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55f9cf437adf]
[strallc:1349655] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f97af429d90]
[strallc:1349655] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f97af429e40]
[strallc:1349655] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55f9cf437ce5]
[strallc:1349655] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 30 06:25 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.95e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000193 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.00012 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000182 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000175 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000165 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.00013 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.00012 sec)
[strallc:1349667] *** Process received signal ***
[strallc:1349667] Signal: Floating point exception (8)
[strallc:1349667] Signal code: Invalid floating point operation (7)
[strallc:1349667] Failing at address: 0x7ff9a0348120
[strallc:1349667] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff9fe642520]
[strallc:1349667] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff9a0348120]
[strallc:1349667] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff9a02c8c1a]
[strallc:1349667] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff9a03683e3]
[strallc:1349667] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff9a0064a13]
[strallc:1349667] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff9a0120ce5]
[strallc:1349667] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff9ee0b52c3]
[strallc:1349667] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff9ee0be7f9]
[strallc:1349667] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff9ee05f628]
[strallc:1349667] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff9ee062c2d]
[strallc:1349667] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff9ee062ea9]
[strallc:1349667] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffa03ecbd23]
[strallc:1349667] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffa03f49b0f]
[strallc:1349667] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffa03f593e5]
[strallc:1349667] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ffa2ae6135d]
[strallc:1349667] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffa2ae61585]
[strallc:1349667] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x556172dc3e09]
[strallc:1349667] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffa09dc425b]
[strallc:1349667] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffa09dca223]
[strallc:1349667] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffa09dcc133]
[strallc:1349667] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffa09dcccf7]
[strallc:1349667] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x556172db8e1f]
[strallc:1349667] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff9fe629d90]
[strallc:1349667] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff9fe629e40]
[strallc:1349667] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x556172db9025]
[strallc:1349667] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 30 06:25 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

[strallc:1349679] *** Process received signal ***
[strallc:1349679] Signal: Floating point exception (8)
[strallc:1349679] Signal code: Invalid floating point operation (7)
[strallc:1349679] Failing at address: 0x7fb777b48120
[strallc:1349679] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb7d5e42520]
[strallc:1349679] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb777b48120]
[strallc:1349679] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb777ac8c1a]
[strallc:1349679] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb777b683e3]
[strallc:1349679] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb777864a13]
[strallc:1349679] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb777920ce5]
[strallc:1349679] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb7c58b52c3]
[strallc:1349679] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb7c58be7f9]
[strallc:1349679] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb7c585f628]
[strallc:1349679] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb7c5862c2d]
[strallc:1349679] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb7c5862ea9]
[strallc:1349679] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb7d69ddd23]
[strallc:1349679] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb7d7149b0f]
[strallc:1349679] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb7d71593e5]
[strallc:1349679] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb80255535d]
[strallc:1349679] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb802555585]
[strallc:1349679] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55c783bf4e95]
[strallc:1349679] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb7db73125b]
[strallc:1349679] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb7db737223]
[strallc:1349679] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb7db739133]
[strallc:1349679] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb7db739cf7]
[strallc:1349679] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55c783beafef]
[strallc:1349679] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb7d5e29d90]
[strallc:1349679] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb7d5e29e40]
[strallc:1349679] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55c783beb1f5]
[strallc:1349679] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 30 06:25 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.93e-06)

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
             time for copying A into supernodes:                0.000073 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000126 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000058 s
             total time spent:                                  0.000071 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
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
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000094 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000080 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000069 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000101 s
             total time spent:                                  0.000141 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000051 s
             total time spent:                                  0.000069 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000057 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000114 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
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
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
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
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000039 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000113 s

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
             time for numeric factorization:                    0.000067 s
             total time spent:                                  0.000098 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000109 s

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
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000077 s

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
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000078 s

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
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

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
[Passed] (0.262 sec)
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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000015 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000050 s

TachoSolver: Release
====================
[Passed] (0.0327 sec)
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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000038 s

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
[Passed] (0.0316 sec)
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
             time for numeric solve:                            0.000024 s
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
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000075 s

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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000064 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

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
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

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
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000055 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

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
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000058 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000077 s
             total time spent:                                  0.000115 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000048 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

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
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000030 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
             time for numeric solve:                            0.000058 s
             total time spent:                                  0.000075 s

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
[Passed] (0.244 sec)

Total Time: 1.29 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.47 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 30 06:25 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.93e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000156 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.53e-05 sec)
[strallc:1349703] *** Process received signal ***
[strallc:1349703] Signal: Floating point exception (8)
[strallc:1349703] Signal code: Invalid floating point operation (7)
[strallc:1349703] Failing at address: 0x7f502d348120
[strallc:1349703] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5095242520]
[strallc:1349703] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f502d348120]
[strallc:1349703] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f502d2c8c1a]
[strallc:1349703] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f502d3683e3]
[strallc:1349703] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f502d064a13]
[strallc:1349703] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f502d120ce5]
[strallc:1349703] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f507eeb52c3]
[strallc:1349703] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f507eebe7f9]
[strallc:1349703] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f507ee5f628]
[strallc:1349703] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f507ee62c2d]
[strallc:1349703] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f507ee62ea9]
[strallc:1349703] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5095996d23]
[strallc:1349703] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5095d90b0f]
[strallc:1349703] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5095da03e5]
[strallc:1349703] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f50b7a0b35d]
[strallc:1349703] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f50b7a0b585]
[strallc:1349703] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x562363adae0b]
[strallc:1349703] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f50b79ae25b]
[strallc:1349703] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f50b79b4223]
[strallc:1349703] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f50b79b6133]
[strallc:1349703] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f50b79b6cf7]
[strallc:1349703] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x562363ac42cf]
[strallc:1349703] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5095229d90]
[strallc:1349703] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5095229e40]
[strallc:1349703] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x562363ac44d5]
[strallc:1349703] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 30 06:25 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.31e-06)

Running unit tests ...

[strallc:1349715] *** Process received signal ***
[strallc:1349715] Signal: Floating point exception (8)
[strallc:1349715] Signal code: Invalid floating point operation (7)
[strallc:1349715] Failing at address: 0x7faad9748120
[strallc:1349715] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fab41642520]
[strallc:1349715] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7faad9748120]
[strallc:1349715] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7faad96c8c1a]
[strallc:1349715] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7faad97683e3]
[strallc:1349715] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7faad9464a13]
[strallc:1349715] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7faad9520ce5]
[strallc:1349715] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fab2b2b52c3]
[strallc:1349715] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fab2b2be7f9]
[strallc:1349715] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fab2b25f628]
[strallc:1349715] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fab2b262c2d]
[strallc:1349715] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fab2b262ea9]
[strallc:1349715] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fab41d96d23]
[strallc:1349715] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fab42190b0f]
[strallc:1349715] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fab421a03e5]
[strallc:1349715] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fab63dd735d]
[strallc:1349715] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fab63dd7585]
[strallc:1349715] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x56379a2d5d01]
[strallc:1349715] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fab63d7a25b]
[strallc:1349715] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fab63d80223]
[strallc:1349715] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fab63d82133]
[strallc:1349715] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fab63d82cf7]
[strallc:1349715] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x56379a2b292f]
[strallc:1349715] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fab41629d90]
[strallc:1349715] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fab41629e40]
[strallc:1349715] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x56379a2b2b35]
[strallc:1349715] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 30 06:25 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 30 06:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

[strallc:1349727] *** Process received signal ***
[strallc:1349727] Signal: Floating point exception (8)
[strallc:1349727] Signal code: Invalid floating point operation (7)
[strallc:1349727] Failing at address: 0x7fa751348120
[strallc:1349727] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa7af642520]
[strallc:1349727] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa751348120]
[strallc:1349727] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa7512c8c1a]
[strallc:1349727] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa7513683e3]
[strallc:1349727] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa751064a13]
[strallc:1349727] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa751120ce5]
[strallc:1349727] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa79f0b52c3]
[strallc:1349727] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa79f0be7f9]
[strallc:1349727] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa79f05f628]
[strallc:1349727] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa79f062c2d]
[strallc:1349727] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa79f062ea9]
[strallc:1349727] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa7b4ecbd23]
[strallc:1349727] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa7b4f49b0f]
[strallc:1349727] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa7b4f593e5]
[strallc:1349727] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa7dbe6035d]
[strallc:1349727] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa7dbe60585]
[strallc:1349727] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x563ecc303ad3]
[strallc:1349727] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa7badc425b]
[strallc:1349727] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa7badca223]
[strallc:1349727] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa7badcc133]
[strallc:1349727] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa7badcccf7]
[strallc:1349727] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x563ecc2f21ff]
[strallc:1349727] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa7af629d90]
[strallc:1349727] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa7af629e40]
[strallc:1349727] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x563ecc2f2405]
[strallc:1349727] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 30 06:26 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runTachoSolverUnitTests" start time: Nov 30 06:26 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.17e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 8.1533e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.601e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000072 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000125 s

ExternalInterface:: factorize time 0.000165529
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
             time for numeric solve:                            0.000013 s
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

tacho:: solve time (10) = 0.000402891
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

tacho:: solve time (10) = 0.000336711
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

ExternalInterface:: analyze time 4.8508e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.215e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000056 s

ExternalInterface:: factorize time 6.7825e-05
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

tacho:: solve time (10) = 0.000375995
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000007 s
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

tacho:: solve time (10) = 0.000350088
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00235 sec)

Total Time: 0.00244 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.14 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 30 06:26 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runMeshMapUnitTests" start time: Nov 30 06:26 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.18e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0119 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00746 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00462 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00226 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00659 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.00017 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.96e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00616 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00617 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00572 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00294 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.0068 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00634 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.0035 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00681 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.13 sec)

Total Time: 8.45 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.57 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Nov 30 06:26 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 30 06:26 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (7e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000106 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.9e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.3e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.4e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.5e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.8e-05 sec)

Total Time: 0.00057 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 30 06:26 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 30 06:26 MST
