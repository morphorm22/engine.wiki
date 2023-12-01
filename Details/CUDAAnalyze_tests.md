Start testing: Dec 01 06:46 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.22e-06)

Running unit tests ...

[strallc:3475867] *** Process received signal ***
[strallc:3475867] Signal: Floating point exception (8)
[strallc:3475867] Signal code: Invalid floating point operation (7)
[strallc:3475867] Failing at address: 0x7f8f6d748120
[strallc:3475867] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8fd5642520]
[strallc:3475867] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8f6d748120]
[strallc:3475867] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8f6d6c8c1a]
[strallc:3475867] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8f6d7683e3]
[strallc:3475867] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8f6d464a13]
[strallc:3475867] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8f6d520ce5]
[strallc:3475867] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8fbf2b52c3]
[strallc:3475867] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8fbf2be7f9]
[strallc:3475867] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8fbf25f628]
[strallc:3475867] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8fbf262c2d]
[strallc:3475867] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8fbf262ea9]
[strallc:3475867] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8fd5d96d23]
[strallc:3475867] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8fd6190b0f]
[strallc:3475867] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8fd61a03e5]
[strallc:3475867] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f8ff7deb35d]
[strallc:3475867] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8ff7deb585]
[strallc:3475867] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_b40dcb2d_346785718createSquareMatrixEv+0xfa)[0x55a65abcb94a]
[strallc:3475867] [17] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55a65abcd1bd]
[strallc:3475867] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8ff7d8e25b]
[strallc:3475867] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8ff7d94223]
[strallc:3475867] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8ff7d96133]
[strallc:3475867] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8ff7d96cf7]
[strallc:3475867] [22] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55a65ab9735f]
[strallc:3475867] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8fd5629d90]
[strallc:3475867] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8fd5629e40]
[strallc:3475867] [25] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55a65ab97565]
[strallc:3475867] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.09 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Dec 01 06:46 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runBLASUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.85e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.0002 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.663 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.38e-05 sec)
[strallc:3475879] *** Process received signal ***
[strallc:3475879] Signal: Floating point exception (8)
[strallc:3475879] Signal code: Invalid floating point operation (7)
[strallc:3475879] Failing at address: 0x7f6183d48120
[strallc:3475879] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6203a42520]
[strallc:3475879] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6183d48120]
[strallc:3475879] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6183cc8c1a]
[strallc:3475879] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6183d683e3]
[strallc:3475879] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6183a64a13]
[strallc:3475879] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6183b20ce5]
[strallc:3475879] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f61864b52c3]
[strallc:3475879] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f61864be7f9]
[strallc:3475879] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f618645f628]
[strallc:3475879] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6186462c2d]
[strallc:3475879] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6186462ea9]
[strallc:3475879] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6203d96d23]
[strallc:3475879] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6208949b0f]
[strallc:3475879] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f62089593e5]
[strallc:3475879] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f620eb5235d]
[strallc:3475879] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f620eb52585]
[strallc:3475879] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5636dbbdbda8]
[strallc:3475879] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f620eaf525b]
[strallc:3475879] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f620eafb223]
[strallc:3475879] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f620eafd133]
[strallc:3475879] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f620eafdcf7]
[strallc:3475879] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests(main+0x4f)[0x5636dbbda08f]
[strallc:3475879] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6203a29d90]
[strallc:3475879] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6203a29e40]
[strallc:3475879] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BLASUnitTests(_start+0x25)[0x5636dbbda295]
[strallc:3475879] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 01 06:46 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElectroThermalUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:3475891] *** Process received signal ***
[strallc:3475891] Signal: Floating point exception (8)
[strallc:3475891] Signal code: Invalid floating point operation (7)
[strallc:3475891] Failing at address: 0x7fd233f48120
[strallc:3475891] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd29be42520]
[strallc:3475891] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd233f48120]
[strallc:3475891] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd233ec8c1a]
[strallc:3475891] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd233f683e3]
[strallc:3475891] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd233c64a13]
[strallc:3475891] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd233d20ce5]
[strallc:3475891] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd285ab52c3]
[strallc:3475891] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd285abe7f9]
[strallc:3475891] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd285a5f628]
[strallc:3475891] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd285a62c2d]
[strallc:3475891] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd285a62ea9]
[strallc:3475891] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd29c9ddd23]
[strallc:3475891] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd29d149b0f]
[strallc:3475891] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd29d1593e5]
[strallc:3475891] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd2be6cf35d]
[strallc:3475891] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd2be6cf585]
[strallc:3475891] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x561e4e1bb0a2]
[strallc:3475891] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd2be53f25b]
[strallc:3475891] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd2be545223]
[strallc:3475891] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd2be547133]
[strallc:3475891] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd2be547cf7]
[strallc:3475891] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x561e4e1b32ef]
[strallc:3475891] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd29be29d90]
[strallc:3475891] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd29be29e40]
[strallc:3475891] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x561e4e1b34f5]
[strallc:3475891] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 01 06:46 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.66e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000303 sec)
[strallc:3475903] *** Process received signal ***
[strallc:3475903] Signal: Floating point exception (8)
[strallc:3475903] Signal code: Invalid floating point operation (7)
[strallc:3475903] Failing at address: 0x7fc306348120
[strallc:3475903] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc36e242520]
[strallc:3475903] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc306348120]
[strallc:3475903] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc3062c8c1a]
[strallc:3475903] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc3063683e3]
[strallc:3475903] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc306064a13]
[strallc:3475903] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc306120ce5]
[strallc:3475903] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc357eb52c3]
[strallc:3475903] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc357ebe7f9]
[strallc:3475903] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc357e5f628]
[strallc:3475903] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc357e62c2d]
[strallc:3475903] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc357e62ea9]
[strallc:3475903] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc36e8cbd23]
[strallc:3475903] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc36e949b0f]
[strallc:3475903] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc36e9593e5]
[strallc:3475903] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc39093f35d]
[strallc:3475903] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc39093f585]
[strallc:3475903] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564f2fbac408]
[strallc:3475903] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc36f5c425b]
[strallc:3475903] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc36f5ca223]
[strallc:3475903] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc36f5cc133]
[strallc:3475903] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc36f5cccf7]
[strallc:3475903] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x564f2fba38ff]
[strallc:3475903] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc36e229d90]
[strallc:3475903] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc36e229e40]
[strallc:3475903] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x564f2fba3b05]
[strallc:3475903] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 01 06:46 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.36e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000165 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000109 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.83e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.68e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.34e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.23e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.6e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.32e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.26e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.17e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (2.99e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000108 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.09e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.8e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.57e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.73e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.72e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.47e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.75e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.45e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.4e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.35e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.36e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.32e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.3e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.31e-05 sec)

Total Time: 0.00147 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 01 06:46 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000363 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.41e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000251 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000981 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000158 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000999 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000122 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000444 sec)

Total Time: 0.00354 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 01 06:46 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runMaterialBasisUnitTests" start time: Dec 01 06:46 MST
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

[Passed] (0.000224 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.42e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000132 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000111 sec)

Total Time: 0.000606 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.29 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 01 06:46 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runReadDataUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.02e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.84e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.96e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.7e-05 sec)
[strallc:3475951] *** Process received signal ***
[strallc:3475951] Signal: Floating point exception (8)
[strallc:3475951] Signal code: Invalid floating point operation (7)
[strallc:3475951] Failing at address: 0x7f96b5548120
[strallc:3475951] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f971d442520]
[strallc:3475951] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f96b5548120]
[strallc:3475951] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f96b54c8c1a]
[strallc:3475951] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f96b55683e3]
[strallc:3475951] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f96b5264a13]
[strallc:3475951] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f96b5320ce5]
[strallc:3475951] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f97070b52c3]
[strallc:3475951] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f97070be7f9]
[strallc:3475951] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f970705f628]
[strallc:3475951] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9707062c2d]
[strallc:3475951] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9707062ea9]
[strallc:3475951] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f971eae3d23]
[strallc:3475951] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f971df90b0f]
[strallc:3475951] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f971dfa03e5]
[strallc:3475951] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f973fb2e35d]
[strallc:3475951] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f973fb2e585]
[strallc:3475951] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5609db0c03c7]
[strallc:3475951] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f971ebc425b]
[strallc:3475951] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f971ebca223]
[strallc:3475951] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f971ebcc133]
[strallc:3475951] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f971ebcccf7]
[strallc:3475951] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests(main+0x4f)[0x5609db0baeef]
[strallc:3475951] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f971d429d90]
[strallc:3475951] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f971d429e40]
[strallc:3475951] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ReadDataUnitTests(_start+0x25)[0x5609db0bb0f5]
[strallc:3475951] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 01 06:46 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.21e-06)

Running unit tests ...

[strallc:3475963] *** Process received signal ***
[strallc:3475963] Signal: Floating point exception (8)
[strallc:3475963] Signal code: Invalid floating point operation (7)
[strallc:3475963] Failing at address: 0x7fc344f48120
[strallc:3475963] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc3ace42520]
[strallc:3475963] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc344f48120]
[strallc:3475963] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc344ec8c1a]
[strallc:3475963] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc344f683e3]
[strallc:3475963] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc344c64a13]
[strallc:3475963] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc344d20ce5]
[strallc:3475963] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc396ab52c3]
[strallc:3475963] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc396abe7f9]
[strallc:3475963] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc396a5f628]
[strallc:3475963] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc396a62c2d]
[strallc:3475963] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc396a62ea9]
[strallc:3475963] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc3ad596d23]
[strallc:3475963] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc3ad990b0f]
[strallc:3475963] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc3ad9a03e5]
[strallc:3475963] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc3cf60b35d]
[strallc:3475963] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc3cf60b585]
[strallc:3475963] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55c57c6e2e74]
[strallc:3475963] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc3cf5ae25b]
[strallc:3475963] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc3cf5b4223]
[strallc:3475963] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc3cf5b6133]
[strallc:3475963] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc3cf5b6cf7]
[strallc:3475963] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55c57c6deeef]
[strallc:3475963] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc3ace29d90]
[strallc:3475963] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc3ace29e40]
[strallc:3475963] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55c57c6df0f5]
[strallc:3475963] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 01 06:46 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElementUnitTests" start time: Dec 01 06:46 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.02e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (7.59e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.73e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (0.000115 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.31e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.29e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.06e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (3.99e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.99e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.44e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.08e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.13e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.13e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.6e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000201 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000176 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.32e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.62e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.45e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.61e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.71e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000133 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.52e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.61e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.62e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.94e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.79e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.4e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.64e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.75e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.13e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.84e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.27e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.3e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.08e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.47e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.28e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.02e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.32e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.26e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.61e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.38e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.08e-05 sec)
[strallc:3475975] *** Process received signal ***
[strallc:3475975] Signal: Floating point exception (8)
[strallc:3475975] Signal code: Invalid floating point operation (7)
[strallc:3475975] Failing at address: 0x7f13be348120
[strallc:3475975] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1447842520]
[strallc:3475975] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f13be348120]
[strallc:3475975] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f13be2c8c1a]
[strallc:3475975] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f13be3683e3]
[strallc:3475975] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f13be064a13]
[strallc:3475975] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f13be120ce5]
[strallc:3475975] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f140feb52c3]
[strallc:3475975] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f140febe7f9]
[strallc:3475975] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f140fe5f628]
[strallc:3475975] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f140fe62c2d]
[strallc:3475975] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f140fe62ea9]
[strallc:3475975] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1447796d23]
[strallc:3475975] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1447f49b0f]
[strallc:3475975] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1447f593e5]
[strallc:3475975] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1448aa435d]
[strallc:3475975] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1448aa4585]
[strallc:3475975] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x55731c68ccb1]
[strallc:3475975] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f144891425b]
[strallc:3475975] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f144891a223]
[strallc:3475975] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f144891c133]
[strallc:3475975] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f144891ccf7]
[strallc:3475975] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests(main+0x4f)[0x55731c65198f]
[strallc:3475975] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1447829d90]
[strallc:3475975] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1447829e40]
[strallc:3475975] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElementUnitTests(_start+0x25)[0x55731c651b95]
[strallc:3475975] *** End of error message ***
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
"runElementUnitTests" end time: Dec 01 06:47 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000251 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (4.87e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.86e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.56e-06 sec)

Total Time: 0.000418 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.28 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 01 06:47 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runTensorNormUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.74e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000335 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000171 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.00075 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 01 06:47 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.59e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.68e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.48e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.46e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.81e-05 sec)

Total Time: 0.000301 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.11 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 01 06:47 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runThermostaticUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000161 sec)
[strallc:3476024] *** Process received signal ***
[strallc:3476024] Signal: Floating point exception (8)
[strallc:3476024] Signal code: Invalid floating point operation (7)
[strallc:3476024] Failing at address: 0x7f63fc348120
[strallc:3476024] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6464242520]
[strallc:3476024] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f63fc348120]
[strallc:3476024] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f63fc2c8c1a]
[strallc:3476024] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f63fc3683e3]
[strallc:3476024] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f63fc064a13]
[strallc:3476024] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f63fc120ce5]
[strallc:3476024] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f644deb52c3]
[strallc:3476024] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f644debe7f9]
[strallc:3476024] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f644de5f628]
[strallc:3476024] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f644de62c2d]
[strallc:3476024] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f644de62ea9]
[strallc:3476024] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6464996d23]
[strallc:3476024] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6464d70b0f]
[strallc:3476024] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6464d803e5]
[strallc:3476024] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f64869a035d]
[strallc:3476024] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f64869a0585]
[strallc:3476024] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557f80d68488]
[strallc:3476024] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f648694325b]
[strallc:3476024] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6486949223]
[strallc:3476024] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f648694b133]
[strallc:3476024] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f648694bcf7]
[strallc:3476024] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests(main+0x4f)[0x557f80d5692f]
[strallc:3476024] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6464229d90]
[strallc:3476024] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6464229e40]
[strallc:3476024] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermostaticUnitTests(_start+0x25)[0x557f80d56b35]
[strallc:3476024] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 01 06:47 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElastostaticUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.1e-06)

Running unit tests ...

[strallc:3476036] *** Process received signal ***
[strallc:3476036] Signal: Floating point exception (8)
[strallc:3476036] Signal code: Invalid floating point operation (7)
[strallc:3476036] Failing at address: 0x7f0971548120
[strallc:3476036] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f09d9442520]
[strallc:3476036] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0971548120]
[strallc:3476036] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f09714c8c1a]
[strallc:3476036] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f09715683e3]
[strallc:3476036] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0971264a13]
[strallc:3476036] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0971320ce5]
[strallc:3476036] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f09c30b52c3]
[strallc:3476036] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f09c30be7f9]
[strallc:3476036] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f09c305f628]
[strallc:3476036] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f09c3062c2d]
[strallc:3476036] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f09c3062ea9]
[strallc:3476036] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f09d9b96d23]
[strallc:3476036] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f09d9f90b0f]
[strallc:3476036] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f09d9fa03e5]
[strallc:3476036] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f09fbbdf35d]
[strallc:3476036] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f09fbbdf585]
[strallc:3476036] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55c64b6e51f3]
[strallc:3476036] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f09fbb8225b]
[strallc:3476036] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f09fbb88223]
[strallc:3476036] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f09fbb8a133]
[strallc:3476036] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f09fbb8acf7]
[strallc:3476036] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55c64b6d313f]
[strallc:3476036] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f09d9429d90]
[strallc:3476036] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f09d9429e40]
[strallc:3476036] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55c64b6d3345]
[strallc:3476036] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 01 06:47 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

Running unit tests ...

[strallc:3476048] *** Process received signal ***
[strallc:3476048] Signal: Floating point exception (8)
[strallc:3476048] Signal code: Invalid floating point operation (7)
[strallc:3476048] Failing at address: 0x7f31e3148120
[strallc:3476048] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f324b042520]
[strallc:3476048] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f31e3148120]
[strallc:3476048] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f31e30c8c1a]
[strallc:3476048] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f31e31683e3]
[strallc:3476048] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f31e2e64a13]
[strallc:3476048] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f31e2f20ce5]
[strallc:3476048] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3234cb52c3]
[strallc:3476048] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3234cbe7f9]
[strallc:3476048] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3234c5f628]
[strallc:3476048] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3234c62c2d]
[strallc:3476048] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3234c62ea9]
[strallc:3476048] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f324bbddd23]
[strallc:3476048] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f324c349b0f]
[strallc:3476048] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f324c3593e5]
[strallc:3476048] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f326d8cb35d]
[strallc:3476048] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f326d8cb585]
[strallc:3476048] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x560e2082b863]
[strallc:3476048] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f326d73b25b]
[strallc:3476048] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f326d741223]
[strallc:3476048] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f326d743133]
[strallc:3476048] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f326d743cf7]
[strallc:3476048] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x560e20817d5f]
[strallc:3476048] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f324b029d90]
[strallc:3476048] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f324b029e40]
[strallc:3476048] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x560e20817f65]
[strallc:3476048] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 01 06:47 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runThermoelasticUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

Running unit tests ...

[strallc:3476060] *** Process received signal ***
[strallc:3476060] Signal: Floating point exception (8)
[strallc:3476060] Signal code: Invalid floating point operation (7)
[strallc:3476060] Failing at address: 0x7f1c0bb48120
[strallc:3476060] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1c73a42520]
[strallc:3476060] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1c0bb48120]
[strallc:3476060] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1c0bac8c1a]
[strallc:3476060] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1c0bb683e3]
[strallc:3476060] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1c0b864a13]
[strallc:3476060] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1c0b920ce5]
[strallc:3476060] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1c5d6b52c3]
[strallc:3476060] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1c5d6be7f9]
[strallc:3476060] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1c5d65f628]
[strallc:3476060] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1c5d662c2d]
[strallc:3476060] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1c5d662ea9]
[strallc:3476060] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1c74196d23]
[strallc:3476060] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1c74590b0f]
[strallc:3476060] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1c745a03e5]
[strallc:3476060] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f1c961b5605]
[strallc:3476060] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x55e6685439e4]
[strallc:3476060] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1c9615c25b]
[strallc:3476060] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1c96162223]
[strallc:3476060] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1c96164133]
[strallc:3476060] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1c96164cf7]
[strallc:3476060] [20] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55e66853f37f]
[strallc:3476060] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1c73a29d90]
[strallc:3476060] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1c73a29e40]
[strallc:3476060] [23] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55e66853f585]
[strallc:3476060] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 01 06:47 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runAugLagStressUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000156 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.79e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (0.000105 sec)
[strallc:3476072] *** Process received signal ***
[strallc:3476072] Signal: Floating point exception (8)
[strallc:3476072] Signal code: Invalid floating point operation (7)
[strallc:3476072] Failing at address: 0x7f711fb48120
[strallc:3476072] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f717de42520]
[strallc:3476072] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f711fb48120]
[strallc:3476072] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f711fac8c1a]
[strallc:3476072] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f711fb683e3]
[strallc:3476072] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f711f864a13]
[strallc:3476072] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f711f920ce5]
[strallc:3476072] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f716d8b52c3]
[strallc:3476072] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f716d8be7f9]
[strallc:3476072] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f716d85f628]
[strallc:3476072] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f716d862c2d]
[strallc:3476072] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f716d862ea9]
[strallc:3476072] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7183705d23]
[strallc:3476072] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f717f149b0f]
[strallc:3476072] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f717f1593e5]
[strallc:3476072] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f71aa54c35d]
[strallc:3476072] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f71aa54c585]
[strallc:3476072] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55ee7b63380e]
[strallc:3476072] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f71837c425b]
[strallc:3476072] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f71837ca223]
[strallc:3476072] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f71837cc133]
[strallc:3476072] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f71837cccf7]
[strallc:3476072] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55ee7b621a6f]
[strallc:3476072] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f717de29d90]
[strallc:3476072] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f717de29e40]
[strallc:3476072] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55ee7b621c75]
[strallc:3476072] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 01 06:47 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElectrostaticsUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.54e-06)

Running unit tests ...

[strallc:3476084] *** Process received signal ***
[strallc:3476084] Signal: Floating point exception (8)
[strallc:3476084] Signal code: Invalid floating point operation (7)
[strallc:3476084] Failing at address: 0x7f6a07148120
[strallc:3476084] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6a6f042520]
[strallc:3476084] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6a07148120]
[strallc:3476084] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6a070c8c1a]
[strallc:3476084] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6a071683e3]
[strallc:3476084] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6a06e64a13]
[strallc:3476084] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6a06f20ce5]
[strallc:3476084] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6a58cb52c3]
[strallc:3476084] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6a58cbe7f9]
[strallc:3476084] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6a58c5f628]
[strallc:3476084] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6a58c62c2d]
[strallc:3476084] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6a58c62ea9]
[strallc:3476084] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6a706bdd23]
[strallc:3476084] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6a6fb90b0f]
[strallc:3476084] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6a6fba03e5]
[strallc:3476084] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6a9183a35d]
[strallc:3476084] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6a9183a585]
[strallc:3476084] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a7112b4b78]
[strallc:3476084] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6a707c425b]
[strallc:3476084] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6a707ca223]
[strallc:3476084] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6a707cc133]
[strallc:3476084] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6a707cccf7]
[strallc:3476084] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55a7112aecaf]
[strallc:3476084] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6a6f029d90]
[strallc:3476084] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6a6f029e40]
[strallc:3476084] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55a7112aeeb5]
[strallc:3476084] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 01 06:47 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElectroelasticUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.53e-07)

Running unit tests ...

[strallc:3476096] *** Process received signal ***
[strallc:3476096] Signal: Floating point exception (8)
[strallc:3476096] Signal code: Invalid floating point operation (7)
[strallc:3476096] Failing at address: 0x7fb076748120
[strallc:3476096] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb0de642520]
[strallc:3476096] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb076748120]
[strallc:3476096] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb0766c8c1a]
[strallc:3476096] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb0767683e3]
[strallc:3476096] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb076464a13]
[strallc:3476096] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb076520ce5]
[strallc:3476096] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb09e2b52c3]
[strallc:3476096] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb09e2be7f9]
[strallc:3476096] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb09e25f628]
[strallc:3476096] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb09e262c2d]
[strallc:3476096] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb09e262ea9]
[strallc:3476096] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb0deccbd23]
[strallc:3476096] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb0ded49b0f]
[strallc:3476096] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb0ded593e5]
[strallc:3476096] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb100d2735d]
[strallc:3476096] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb100d27585]
[strallc:3476096] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55edc9c69960]
[strallc:3476096] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb0df9c425b]
[strallc:3476096] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb0df9ca223]
[strallc:3476096] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb0df9cc133]
[strallc:3476096] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb0df9cccf7]
[strallc:3476096] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55edc9c668ff]
[strallc:3476096] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb0de629d90]
[strallc:3476096] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb0de629e40]
[strallc:3476096] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55edc9c66b05]
[strallc:3476096] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 01 06:47 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.11e-06)

Running unit tests ...

[strallc:3476108] *** Process received signal ***
[strallc:3476108] Signal: Floating point exception (8)
[strallc:3476108] Signal code: Invalid floating point operation (7)
[strallc:3476108] Failing at address: 0x7f3722748120
[strallc:3476108] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f378a642520]
[strallc:3476108] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3722748120]
[strallc:3476108] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f37226c8c1a]
[strallc:3476108] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f37227683e3]
[strallc:3476108] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3722464a13]
[strallc:3476108] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3722520ce5]
[strallc:3476108] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f37742b52c3]
[strallc:3476108] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f37742be7f9]
[strallc:3476108] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f377425f628]
[strallc:3476108] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3774262c2d]
[strallc:3476108] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3774262ea9]
[strallc:3476108] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f378ad96d23]
[strallc:3476108] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f378b170b0f]
[strallc:3476108] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f378b1803e5]
[strallc:3476108] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f37acd91605]
[strallc:3476108] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x562fef1b77c3]
[strallc:3476108] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f37acd3825b]
[strallc:3476108] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f37acd3e223]
[strallc:3476108] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f37acd40133]
[strallc:3476108] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f37acd40cf7]
[strallc:3476108] [20] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x562fef1b44cf]
[strallc:3476108] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f378a629d90]
[strallc:3476108] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f378a629e40]
[strallc:3476108] [23] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x562fef1b46d5]
[strallc:3476108] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 01 06:47 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.66e-06)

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
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000112 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000058 s
             total time spent:                                  0.000070 s

TachoSolver: Release
====================
[Passed] (0.00101 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000314 sec)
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
[Passed] (0.000515 sec)
[strallc:3476120] *** Process received signal ***
[strallc:3476120] Signal: Floating point exception (8)
[strallc:3476120] Signal code: Invalid floating point operation (7)
[strallc:3476120] Failing at address: 0x7f50cc548120
[strallc:3476120] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5131c42520]
[strallc:3476120] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f50cc548120]
[strallc:3476120] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f50cc4c8c1a]
[strallc:3476120] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f50cc5683e3]
[strallc:3476120] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f50cc264a13]
[strallc:3476120] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f50cc320ce5]
[strallc:3476120] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f50f36b52c3]
[strallc:3476120] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f50f36be7f9]
[strallc:3476120] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f50f365f628]
[strallc:3476120] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f50f3662c2d]
[strallc:3476120] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f50f3662ea9]
[strallc:3476120] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f51322cbd23]
[strallc:3476120] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5132349b0f]
[strallc:3476120] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f51323593e5]
[strallc:3476120] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f5156fba35d]
[strallc:3476120] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5156fba585]
[strallc:3476120] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5574a532e0f6]
[strallc:3476120] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5132fc425b]
[strallc:3476120] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5132fca223]
[strallc:3476120] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5132fcc133]
[strallc:3476120] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5132fcccf7]
[strallc:3476120] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5574a5313adf]
[strallc:3476120] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5131c29d90]
[strallc:3476120] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5131c29e40]
[strallc:3476120] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5574a5313ce5]
[strallc:3476120] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 01 06:47 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.34e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000188 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000123 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000179 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000175 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000164 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000127 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000121 sec)
[strallc:3476132] *** Process received signal ***
[strallc:3476132] Signal: Floating point exception (8)
[strallc:3476132] Signal code: Invalid floating point operation (7)
[strallc:3476132] Failing at address: 0x7f8dbd148120
[strallc:3476132] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8e1b442520]
[strallc:3476132] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8dbd148120]
[strallc:3476132] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8dbd0c8c1a]
[strallc:3476132] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8dbd1683e3]
[strallc:3476132] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8dbce64a13]
[strallc:3476132] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8dbcf20ce5]
[strallc:3476132] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8e0aeb52c3]
[strallc:3476132] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8e0aebe7f9]
[strallc:3476132] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8e0ae5f628]
[strallc:3476132] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8e0ae62c2d]
[strallc:3476132] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8e0ae62ea9]
[strallc:3476132] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8e20ccbd23]
[strallc:3476132] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8e20d49b0f]
[strallc:3476132] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8e20d593e5]
[strallc:3476132] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f8e47cc635d]
[strallc:3476132] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8e47cc6585]
[strallc:3476132] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x56045b2b0e09]
[strallc:3476132] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8e26bc425b]
[strallc:3476132] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8e26bca223]
[strallc:3476132] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8e26bcc133]
[strallc:3476132] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8e26bcccf7]
[strallc:3476132] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x56045b2a5e1f]
[strallc:3476132] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8e1b429d90]
[strallc:3476132] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8e1b429e40]
[strallc:3476132] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x56045b2a6025]
[strallc:3476132] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 01 06:47 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

[strallc:3476144] *** Process received signal ***
[strallc:3476144] Signal: Floating point exception (8)
[strallc:3476144] Signal code: Invalid floating point operation (7)
[strallc:3476144] Failing at address: 0x7f71efb48120
[strallc:3476144] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f724de42520]
[strallc:3476144] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f71efb48120]
[strallc:3476144] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f71efac8c1a]
[strallc:3476144] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f71efb683e3]
[strallc:3476144] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f71ef864a13]
[strallc:3476144] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f71ef920ce5]
[strallc:3476144] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f723d8b52c3]
[strallc:3476144] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f723d8be7f9]
[strallc:3476144] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f723d85f628]
[strallc:3476144] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f723d862c2d]
[strallc:3476144] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f723d862ea9]
[strallc:3476144] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f724e9ddd23]
[strallc:3476144] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f724f149b0f]
[strallc:3476144] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f724f1593e5]
[strallc:3476144] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f727a51535d]
[strallc:3476144] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f727a515585]
[strallc:3476144] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55780c976e95]
[strallc:3476144] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f725373125b]
[strallc:3476144] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7253737223]
[strallc:3476144] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7253739133]
[strallc:3476144] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7253739cf7]
[strallc:3476144] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55780c96cfef]
[strallc:3476144] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f724de29d90]
[strallc:3476144] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f724de29e40]
[strallc:3476144] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55780c96d1f5]
[strallc:3476144] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 01 06:47 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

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
             time for copying A into supernodes:                0.000086 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000140 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000060 s
             total time spent:                                  0.000073 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000036 s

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
[Passed] (0.696 sec)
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
             total time spent:                                  0.000029 s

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
             time for copying A into supernodes:                0.000040 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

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
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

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
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000060 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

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
             time for extra work e.g.,copy rhs:                 0.000024 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000048 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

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
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000057 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000050 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000025 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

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
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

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
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000052 s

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
[Passed] (0.237 sec)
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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000019 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000029 s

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
[Passed] (0.0315 sec)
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
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000044 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.0257 sec)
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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000046 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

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
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000047 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000100 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000030 s
             time for numeric solve:                            0.000031 s
             total time spent:                                  0.000061 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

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
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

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
             time for extra work e.g.,copy rhs:                 0.000017 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000066 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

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
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000041 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000092 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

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
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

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
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000067 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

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
             time for numeric solve:                            0.000042 s
             total time spent:                                  0.000054 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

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
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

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
             time for extra work e.g.,copy rhs:                 0.000026 s
             time for numeric solve:                            0.000025 s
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
[Passed] (0.257 sec)

Total Time: 1.27 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.50 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 01 06:47 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.03e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000152 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.33e-05 sec)
[strallc:3476168] *** Process received signal ***
[strallc:3476168] Signal: Floating point exception (8)
[strallc:3476168] Signal code: Invalid floating point operation (7)
[strallc:3476168] Failing at address: 0x7ff5e9548120
[strallc:3476168] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff651442520]
[strallc:3476168] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff5e9548120]
[strallc:3476168] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff5e94c8c1a]
[strallc:3476168] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff5e95683e3]
[strallc:3476168] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff5e9264a13]
[strallc:3476168] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff5e9320ce5]
[strallc:3476168] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff63b0b52c3]
[strallc:3476168] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff63b0be7f9]
[strallc:3476168] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff63b05f628]
[strallc:3476168] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff63b062c2d]
[strallc:3476168] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff63b062ea9]
[strallc:3476168] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff651acbd23]
[strallc:3476168] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff651b49b0f]
[strallc:3476168] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff651b593e5]
[strallc:3476168] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7ff673b3b35d]
[strallc:3476168] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff673b3b585]
[strallc:3476168] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55e838ef4e0b]
[strallc:3476168] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff6527c425b]
[strallc:3476168] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff6527ca223]
[strallc:3476168] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff6527cc133]
[strallc:3476168] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff6527cccf7]
[strallc:3476168] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e838ede2cf]
[strallc:3476168] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff651429d90]
[strallc:3476168] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff651429e40]
[strallc:3476168] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e838ede4d5]
[strallc:3476168] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 01 06:47 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.58e-06)

Running unit tests ...

[strallc:3476180] *** Process received signal ***
[strallc:3476180] Signal: Floating point exception (8)
[strallc:3476180] Signal code: Invalid floating point operation (7)
[strallc:3476180] Failing at address: 0x7f521cb48120
[strallc:3476180] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5284a42520]
[strallc:3476180] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f521cb48120]
[strallc:3476180] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f521cac8c1a]
[strallc:3476180] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f521cb683e3]
[strallc:3476180] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f521c864a13]
[strallc:3476180] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f521c920ce5]
[strallc:3476180] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f526e6b52c3]
[strallc:3476180] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f526e6be7f9]
[strallc:3476180] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f526e65f628]
[strallc:3476180] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f526e662c2d]
[strallc:3476180] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7f526e662ea9]
[strallc:3476180] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5286105d23]
[strallc:3476180] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5285590b0f]
[strallc:3476180] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f52855a03e5]
[strallc:3476180] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f52a729a35d]
[strallc:3476180] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f52a729a585]
[strallc:3476180] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x55acf9cebd01]
[strallc:3476180] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f52861c425b]
[strallc:3476180] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f52861ca223]
[strallc:3476180] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f52861cc133]
[strallc:3476180] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f52861cccf7]
[strallc:3476180] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55acf9cc892f]
[strallc:3476180] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5284a29d90]
[strallc:3476180] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5284a29e40]
[strallc:3476180] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55acf9cc8b35]
[strallc:3476180] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 01 06:47 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

[strallc:3476192] *** Process received signal ***
[strallc:3476192] Signal: Floating point exception (8)
[strallc:3476192] Signal code: Invalid floating point operation (7)
[strallc:3476192] Failing at address: 0x7fa4a6148120
[strallc:3476192] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa504442520]
[strallc:3476192] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa4a6148120]
[strallc:3476192] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa4a60c8c1a]
[strallc:3476192] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa4a61683e3]
[strallc:3476192] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa4a5e64a13]
[strallc:3476192] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tv7sn53hhymestdpftx3mddie722zzyy/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa4a5f20ce5]
[strallc:3476192] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa4f3eb52c3]
[strallc:3476192] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa4f3ebe7f9]
[strallc:3476192] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa4f3e5f628]
[strallc:3476192] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa4f3e62c2d]
[strallc:3476192] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-izu35iusqo2paz3svxdjijr3ffbk6fnr/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa4f3e62ea9]
[strallc:3476192] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa509ccbd23]
[strallc:3476192] [12] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa509d49b0f]
[strallc:3476192] [13] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa509d593e5]
[strallc:3476192] [14] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa530c7035d]
[strallc:3476192] [15] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa530c70585]
[strallc:3476192] [16] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5588cb28fad3]
[strallc:3476192] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa50fbc425b]
[strallc:3476192] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa50fbca223]
[strallc:3476192] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa50fbcc133]
[strallc:3476192] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7d3fzylwqfiikeb7657ycn4skpwv5ftj/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa50fbcccf7]
[strallc:3476192] [21] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5588cb27e1ff]
[strallc:3476192] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa504429d90]
[strallc:3476192] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa504429e40]
[strallc:3476192] [24] /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5588cb27e405]
[strallc:3476192] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 01 06:47 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runTachoSolverUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.78e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.9474e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.435e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000079 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000131 s

ExternalInterface:: factorize time 0.00016915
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

tacho:: solve time (10) = 0.000400895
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

tacho:: solve time (10) = 0.000324997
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

ExternalInterface:: analyze time 4.7396e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.979e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000054 s

ExternalInterface:: factorize time 6.4016e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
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

tacho:: solve time (10) = 0.000383656
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000017 s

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

tacho:: solve time (10) = 0.000348381
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00234 sec)

Total Time: 0.00243 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 01 06:47 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-vk5vcjbkvf2o3b5mhik6fpmew5eun54i/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests
"runMeshMapUnitTests" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.38e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0117 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00749 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00463 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00225 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.0065 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000185 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (9.88e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00639 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0062 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00572 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00294 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00679 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.0063 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00349 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00677 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.211 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.07 sec)

Total Time: 8.4 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.54 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 01 06:47 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-vsjtxsx/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 01 06:47 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2.4e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.7e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (8e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (6e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (5e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (5e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (4e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (5e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (1.4e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (4e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (6e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.7e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000186 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (5.9e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (3.9e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (7e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (5.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (2.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (6.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (3e-05 sec)

Total Time: 0.000954 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 01 06:47 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 01 06:47 MST
