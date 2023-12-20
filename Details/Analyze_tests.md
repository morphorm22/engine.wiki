Start testing: Dec 20 04:16 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.42e-06)

Running unit tests ...

[strallc:3731436] *** Process received signal ***
[strallc:3731436] Signal: Floating point exception (8)
[strallc:3731436] Signal code: Invalid floating point operation (7)
[strallc:3731436] Failing at address: 0x7f5193948120
[strallc:3731436] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5198c42520]
[strallc:3731436] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5193948120]
[strallc:3731436] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f51938c8c1a]
[strallc:3731436] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f51939683e3]
[strallc:3731436] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5193664a13]
[strallc:3731436] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5193720ce5]
[strallc:3731436] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5193cf02c3]
[strallc:3731436] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5193cf97f9]
[strallc:3731436] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5193c9a628]
[strallc:3731436] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5193c9dc2d]
[strallc:3731436] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5193c9dea9]
[strallc:3731436] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5199796d23]
[strallc:3731436] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f51a279648f]
[strallc:3731436] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f51a27a5d75]
[strallc:3731436] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f51a2876da5]
[strallc:3731436] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f51a2877285]
[strallc:3731436] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x562e6f60b796]
[strallc:3731436] [17] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x562e6f60d1ad]
[strallc:3731436] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f51a28431cb]
[strallc:3731436] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f51a2849183]
[strallc:3731436] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f51a284b093]
[strallc:3731436] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f51a284bc57]
[strallc:3731436] [22] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x562e6f5e3b7f]
[strallc:3731436] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5198c29d90]
[strallc:3731436] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5198c29e40]
[strallc:3731436] [25] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x562e6f5e3c75]
[strallc:3731436] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 20 04:16 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runBLASUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (6.26e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (3.36e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.95e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.46e-06 sec)
[strallc:3731443] *** Process received signal ***
[strallc:3731443] Signal: Floating point exception (8)
[strallc:3731443] Signal code: Invalid floating point operation (7)
[strallc:3731443] Failing at address: 0x7f3253948120
[strallc:3731443] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3262842520]
[strallc:3731443] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3253948120]
[strallc:3731443] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f32538c8c1a]
[strallc:3731443] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f32539683e3]
[strallc:3731443] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3253664a13]
[strallc:3731443] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3253720ce5]
[strallc:3731443] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3253cf02c3]
[strallc:3731443] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3253cf97f9]
[strallc:3731443] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3253c9a628]
[strallc:3731443] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3253c9dc2d]
[strallc:3731443] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3253c9dea9]
[strallc:3731443] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3262eafd23]
[strallc:3731443] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f32633a948f]
[strallc:3731443] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f32633b8d75]
[strallc:3731443] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3263b4fda5]
[strallc:3731443] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3263b50285]
[strallc:3731443] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5620b996eca8]
[strallc:3731443] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3263b1c1cb]
[strallc:3731443] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3263b22183]
[strallc:3731443] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3263b24093]
[strallc:3731443] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3263b24c57]
[strallc:3731443] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BLASUnitTests(main+0x4f)[0x5620b996c9af]
[strallc:3731443] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3262829d90]
[strallc:3731443] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3262829e40]
[strallc:3731443] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BLASUnitTests(_start+0x25)[0x5620b996caa5]
[strallc:3731443] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 20 04:16 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runElectroThermalUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

Running unit tests ...

[strallc:3731450] *** Process received signal ***
[strallc:3731450] Signal: Floating point exception (8)
[strallc:3731450] Signal code: Invalid floating point operation (7)
[strallc:3731450] Failing at address: 0x7f960c148120
[strallc:3731450] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9611442520]
[strallc:3731450] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f960c148120]
[strallc:3731450] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f960c0c8c1a]
[strallc:3731450] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f960c1683e3]
[strallc:3731450] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f960be64a13]
[strallc:3731450] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f960bf20ce5]
[strallc:3731450] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f960c4f02c3]
[strallc:3731450] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f960c4f97f9]
[strallc:3731450] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f960c49a628]
[strallc:3731450] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f960c49dc2d]
[strallc:3731450] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f960c49dea9]
[strallc:3731450] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9612514d23]
[strallc:3731450] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f961259b48f]
[strallc:3731450] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f96125aad75]
[strallc:3731450] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f961b0bbda5]
[strallc:3731450] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f961b0bc285]
[strallc:3731450] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55de6ed58712]
[strallc:3731450] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f961b0881cb]
[strallc:3731450] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f961b08e183]
[strallc:3731450] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f961b090093]
[strallc:3731450] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f961b090c57]
[strallc:3731450] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55de6ed5644f]
[strallc:3731450] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9611429d90]
[strallc:3731450] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9611429e40]
[strallc:3731450] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55de6ed56545]
[strallc:3731450] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 20 04:16 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.79e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000364 sec)
[strallc:3731457] *** Process received signal ***
[strallc:3731457] Signal: Floating point exception (8)
[strallc:3731457] Signal code: Invalid floating point operation (7)
[strallc:3731457] Failing at address: 0x7ff466148120
[strallc:3731457] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff46b442520]
[strallc:3731457] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff466148120]
[strallc:3731457] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff4660c8c1a]
[strallc:3731457] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff4661683e3]
[strallc:3731457] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff465e64a13]
[strallc:3731457] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff465f20ce5]
[strallc:3731457] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff4664f02c3]
[strallc:3731457] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff4664f97f9]
[strallc:3731457] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff46649a628]
[strallc:3731457] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff46649dc2d]
[strallc:3731457] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff46649dea9]
[strallc:3731457] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff46bb96d23]
[strallc:3731457] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff46c54048f]
[strallc:3731457] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff46c54fd75]
[strallc:3731457] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff474f98da5]
[strallc:3731457] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff474f99285]
[strallc:3731457] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55db356e7d6e]
[strallc:3731457] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff474e3e1cb]
[strallc:3731457] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff474e44183]
[strallc:3731457] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff474e46093]
[strallc:3731457] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff474e46c57]
[strallc:3731457] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55db356e38df]
[strallc:3731457] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff46b429d90]
[strallc:3731457] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff46b429e40]
[strallc:3731457] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55db356e39d5]
[strallc:3731457] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 20 04:16 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.72e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000191 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000135 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.98e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.99e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (5.12e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.82e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.82e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.86e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.35e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.84e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (6.55e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000205 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (8.37e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (7.73e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (7.41e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (7.76e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (7.67e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (7.24e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (7.87e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (8.91e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (7.25e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (7.02e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (7.04e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.97e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.97e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.95e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.94e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (7.03e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.93e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.96e-05 sec)

Total Time: 0.00273 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 20 04:16 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000247 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.85e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000217 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00151 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000168 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00149 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000151 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000375 sec)

Total Time: 0.00437 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 20 04:16 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runMaterialBasisUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.29e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.00046 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000155 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000141 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000153 sec)

Total Time: 0.00106 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 20 04:16 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runReadDataUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.82e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (1.15e-05 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (1.11e-05 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (2.38e-05 sec)
[strallc:3731485] *** Process received signal ***
[strallc:3731485] Signal: Floating point exception (8)
[strallc:3731485] Signal code: Invalid floating point operation (7)
[strallc:3731485] Failing at address: 0x7f2589d48120
[strallc:3731485] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f258f042520]
[strallc:3731485] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2589d48120]
[strallc:3731485] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2589cc8c1a]
[strallc:3731485] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2589d683e3]
[strallc:3731485] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2589a64a13]
[strallc:3731485] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2589b20ce5]
[strallc:3731485] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f258a0f02c3]
[strallc:3731485] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f258a0f97f9]
[strallc:3731485] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f258a09a628]
[strallc:3731485] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f258a09dc2d]
[strallc:3731485] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f258a09dea9]
[strallc:3731485] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f258f796d23]
[strallc:3731485] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f259014048f]
[strallc:3731485] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f259014fd75]
[strallc:3731485] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2598a5ada5]
[strallc:3731485] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2598a5b285]
[strallc:3731485] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55b9858a3927]
[strallc:3731485] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2598a271cb]
[strallc:3731485] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2598a2d183]
[strallc:3731485] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2598a2f093]
[strallc:3731485] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2598a2fc57]
[strallc:3731485] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ReadDataUnitTests(main+0x4f)[0x55b98589f57f]
[strallc:3731485] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f258f029d90]
[strallc:3731485] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f258f029e40]
[strallc:3731485] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ReadDataUnitTests(_start+0x25)[0x55b98589f675]
[strallc:3731485] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.23 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Dec 20 04:16 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

[strallc:3731492] *** Process received signal ***
[strallc:3731492] Signal: Floating point exception (8)
[strallc:3731492] Signal code: Invalid floating point operation (7)
[strallc:3731492] Failing at address: 0x7fb34ff48120
[strallc:3731492] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb355242520]
[strallc:3731492] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb34ff48120]
[strallc:3731492] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb34fec8c1a]
[strallc:3731492] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb34ff683e3]
[strallc:3731492] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb34fc64a13]
[strallc:3731492] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb34fd20ce5]
[strallc:3731492] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb3502f02c3]
[strallc:3731492] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb3502f97f9]
[strallc:3731492] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb35029a628]
[strallc:3731492] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb35029dc2d]
[strallc:3731492] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb35029dea9]
[strallc:3731492] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb355996d23]
[strallc:3731492] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb35634048f]
[strallc:3731492] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb35634fd75]
[strallc:3731492] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb35ed83da5]
[strallc:3731492] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb35ed84285]
[strallc:3731492] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55f9cb4d1b82]
[strallc:3731492] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb35ec291cb]
[strallc:3731492] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb35ec2f183]
[strallc:3731492] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb35ec31093]
[strallc:3731492] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb35ec31c57]
[strallc:3731492] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55f9cb4cf3df]
[strallc:3731492] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb355229d90]
[strallc:3731492] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb355229e40]
[strallc:3731492] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55f9cb4cf4d5]
[strallc:3731492] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 20 04:16 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runElementUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.21e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.78e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (7.73e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (6.33e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (3.26e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (5.89e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (6.65e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (1.21e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (2.75e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (8.04e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (6.47e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (9.33e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (0.000145 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (1.37e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000466 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000538 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (4.22e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (8.42e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.43e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (1.04e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (8.16e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000365 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (0.000153 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.1e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (6.93e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (6.53e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (1.75e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (8.13e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (1.57e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (5.46e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (5.69e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (2.35e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (8.63e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (6.42e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.3e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (0.000116 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (6.91e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (2.98e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (8.25e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (6.25e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (7.78e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (6.69e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (0.000179 sec)
[strallc:3731499] *** Process received signal ***
[strallc:3731499] Signal: Floating point exception (8)
[strallc:3731499] Signal code: Invalid floating point operation (7)
[strallc:3731499] Failing at address: 0x7f1ebfd48120
[strallc:3731499] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1ece242520]
[strallc:3731499] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1ebfd48120]
[strallc:3731499] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1ebfcc8c1a]
[strallc:3731499] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1ebfd683e3]
[strallc:3731499] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1ebfa64a13]
[strallc:3731499] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1ebfb20ce5]
[strallc:3731499] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1ec00f02c3]
[strallc:3731499] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1ec00f97f9]
[strallc:3731499] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1ec009a628]
[strallc:3731499] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1ec009dc2d]
[strallc:3731499] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1ec009dea9]
[strallc:3731499] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1ece492d23]
[strallc:3731499] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1ece9e848f]
[strallc:3731499] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1ece9f7d75]
[strallc:3731499] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1ecf0b6da5]
[strallc:3731499] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1ecf0b7285]
[strallc:3731499] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a4ea9519a8]
[strallc:3731499] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1ecef5c1cb]
[strallc:3731499] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1ecef62183]
[strallc:3731499] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1ecef64093]
[strallc:3731499] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1ecef64c57]
[strallc:3731499] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElementUnitTests(main+0x4f)[0x55a4ea927e9f]
[strallc:3731499] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1ece229d90]
[strallc:3731499] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1ece229e40]
[strallc:3731499] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElementUnitTests(_start+0x25)[0x55a4ea927f95]
[strallc:3731499] *** End of error message ***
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
"runElementUnitTests" end time: Dec 20 04:16 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.12e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000689 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000169 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.52e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.67e-05 sec)

Total Time: 0.0011 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 20 04:16 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runTensorNormUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000351 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000119 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (9.33e-05 sec)

Total Time: 0.000701 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 20 04:16 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.84e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.95e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.42e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.41e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.3e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.5e-06 sec)

Total Time: 0.000122 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 20 04:16 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runThermostaticUnitTests" start time: Dec 20 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.68e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000407 sec)
[strallc:3731529] *** Process received signal ***
[strallc:3731529] Signal: Floating point exception (8)
[strallc:3731529] Signal code: Invalid floating point operation (7)
[strallc:3731529] Failing at address: 0x7fe121348120
[strallc:3731529] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe126642520]
[strallc:3731529] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe121348120]
[strallc:3731529] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe1212c8c1a]
[strallc:3731529] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe1213683e3]
[strallc:3731529] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe121064a13]
[strallc:3731529] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe121120ce5]
[strallc:3731529] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe1216f02c3]
[strallc:3731529] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe1216f97f9]
[strallc:3731529] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe12169a628]
[strallc:3731529] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe12169dc2d]
[strallc:3731529] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe12169dea9]
[strallc:3731529] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe127714d23]
[strallc:3731529] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe12778948f]
[strallc:3731529] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe127798d75]
[strallc:3731529] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe1301d8da5]
[strallc:3731529] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe1301d9285]
[strallc:3731529] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f6e96fec68]
[strallc:3731529] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe1278b91cb]
[strallc:3731529] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe1278bf183]
[strallc:3731529] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe1278c1093]
[strallc:3731529] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe1278c1c57]
[strallc:3731529] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55f6e96ee22f]
[strallc:3731529] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe126629d90]
[strallc:3731529] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe126629e40]
[strallc:3731529] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55f6e96ee325]
[strallc:3731529] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.23 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Dec 20 04:17 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runElastostaticUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.86e-06)

Running unit tests ...

[strallc:3731536] *** Process received signal ***
[strallc:3731536] Signal: Floating point exception (8)
[strallc:3731536] Signal code: Invalid floating point operation (7)
[strallc:3731536] Failing at address: 0x7f9481548120
[strallc:3731536] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9486842520]
[strallc:3731536] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9481548120]
[strallc:3731536] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f94814c8c1a]
[strallc:3731536] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f94815683e3]
[strallc:3731536] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9481264a13]
[strallc:3731536] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9481320ce5]
[strallc:3731536] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f94818f02c3]
[strallc:3731536] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f94818f97f9]
[strallc:3731536] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f948189a628]
[strallc:3731536] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f948189dc2d]
[strallc:3731536] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f948189dea9]
[strallc:3731536] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9486f96d23]
[strallc:3731536] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f948790148f]
[strallc:3731536] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9487910d75]
[strallc:3731536] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9490350da5]
[strallc:3731536] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9490351285]
[strallc:3731536] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x563eb3900323]
[strallc:3731536] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f94901f61cb]
[strallc:3731536] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f94901fc183]
[strallc:3731536] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f94901fe093]
[strallc:3731536] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f94901fec57]
[strallc:3731536] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticUnitTests(main+0x4f)[0x563eb38f011f]
[strallc:3731536] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9486829d90]
[strallc:3731536] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9486829e40]
[strallc:3731536] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticUnitTests(_start+0x25)[0x563eb38f0215]
[strallc:3731536] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.22 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Dec 20 04:17 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

[strallc:3731546] *** Process received signal ***
[strallc:3731546] Signal: Floating point exception (8)
[strallc:3731546] Signal code: Invalid floating point operation (7)
[strallc:3731546] Failing at address: 0x7f2fcd148120
[strallc:3731546] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2fd2442520]
[strallc:3731546] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2fcd148120]
[strallc:3731546] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2fcd0c8c1a]
[strallc:3731546] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2fcd1683e3]
[strallc:3731546] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2fcce64a13]
[strallc:3731546] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2fccf20ce5]
[strallc:3731546] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2fcd4f02c3]
[strallc:3731546] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2fcd4f97f9]
[strallc:3731546] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2fcd49a628]
[strallc:3731546] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2fcd49dc2d]
[strallc:3731546] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2fcd49dea9]
[strallc:3731546] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2fd2f96d23]
[strallc:3731546] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2fdbfb248f]
[strallc:3731546] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2fdbfc1d75]
[strallc:3731546] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2fdc092da5]
[strallc:3731546] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2fdc093285]
[strallc:3731546] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5601c3458273]
[strallc:3731546] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2fdc05f1cb]
[strallc:3731546] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2fdc065183]
[strallc:3731546] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2fdc067093]
[strallc:3731546] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2fdc067c57]
[strallc:3731546] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5601c344395f]
[strallc:3731546] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2fd2429d90]
[strallc:3731546] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2fd2429e40]
[strallc:3731546] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5601c3443a55]
[strallc:3731546] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 20 04:17 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runThermoelasticUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.49e-06)

Running unit tests ...

[strallc:3731553] *** Process received signal ***
[strallc:3731553] Signal: Floating point exception (8)
[strallc:3731553] Signal code: Invalid floating point operation (7)
[strallc:3731553] Failing at address: 0x7f482b948120
[strallc:3731553] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4830c42520]
[strallc:3731553] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f482b948120]
[strallc:3731553] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f482b8c8c1a]
[strallc:3731553] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f482b9683e3]
[strallc:3731553] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f482b664a13]
[strallc:3731553] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f482b720ce5]
[strallc:3731553] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f482bcf02c3]
[strallc:3731553] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f482bcf97f9]
[strallc:3731553] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f482bc9a628]
[strallc:3731553] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f482bc9dc2d]
[strallc:3731553] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f482bc9dea9]
[strallc:3731553] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f48312afd23]
[strallc:3731553] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4831d5848f]
[strallc:3731553] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4831d67d75]
[strallc:3731553] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f483a6fb540]
[strallc:3731553] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55f1ff4e3c89]
[strallc:3731553] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4831de01cb]
[strallc:3731553] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4831de6183]
[strallc:3731553] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4831de8093]
[strallc:3731553] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4831de8c57]
[strallc:3731553] [20] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55f1ff4e090f]
[strallc:3731553] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4830c29d90]
[strallc:3731553] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4830c29e40]
[strallc:3731553] [23] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55f1ff4e0a05]
[strallc:3731553] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.22 sec
----------------------------------------------------------
Test Failed.
"runThermoelasticUnitTests" end time: Dec 20 04:17 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runAugLagStressUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.76e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000113 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (6.12e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (8.58e-05 sec)
[strallc:3731560] *** Process received signal ***
[strallc:3731560] Signal: Floating point exception (8)
[strallc:3731560] Signal code: Invalid floating point operation (7)
[strallc:3731560] Failing at address: 0x7fca54748120
[strallc:3731560] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fca5a042520]
[strallc:3731560] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fca54748120]
[strallc:3731560] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fca546c8c1a]
[strallc:3731560] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fca547683e3]
[strallc:3731560] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fca54464a13]
[strallc:3731560] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fca54520ce5]
[strallc:3731560] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fca54af02c3]
[strallc:3731560] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fca54af97f9]
[strallc:3731560] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fca54a9a628]
[strallc:3731560] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fca54a9dc2d]
[strallc:3731560] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fca54a9dea9]
[strallc:3731560] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fca5b85bd23]
[strallc:3731560] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fca5b8d048f]
[strallc:3731560] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fca5b8dfd75]
[strallc:3731560] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fca64321da5]
[strallc:3731560] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fca64322285]
[strallc:3731560] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ec2d8f0138]
[strallc:3731560] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fca5b9e01cb]
[strallc:3731560] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fca5b9e6183]
[strallc:3731560] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fca5b9e8093]
[strallc:3731560] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fca5b9e8c57]
[strallc:3731560] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55ec2d8e679f]
[strallc:3731560] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fca5a029d90]
[strallc:3731560] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fca5a029e40]
[strallc:3731560] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55ec2d8e6895]
[strallc:3731560] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 20 04:17 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runElectrostaticsUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.75e-06)

Running unit tests ...

[strallc:3731567] *** Process received signal ***
[strallc:3731567] Signal: Floating point exception (8)
[strallc:3731567] Signal code: Invalid floating point operation (7)
[strallc:3731567] Failing at address: 0x7fca33348120
[strallc:3731567] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fca38642520]
[strallc:3731567] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fca33348120]
[strallc:3731567] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fca332c8c1a]
[strallc:3731567] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fca333683e3]
[strallc:3731567] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fca33064a13]
[strallc:3731567] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fca33120ce5]
[strallc:3731567] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fca336f02c3]
[strallc:3731567] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fca336f97f9]
[strallc:3731567] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fca3369a628]
[strallc:3731567] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fca3369dc2d]
[strallc:3731567] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fca3369dea9]
[strallc:3731567] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fca39727d23]
[strallc:3731567] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fca397a948f]
[strallc:3731567] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fca397b8d75]
[strallc:3731567] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fca421ebda5]
[strallc:3731567] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fca421ec285]
[strallc:3731567] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ac2f26f748]
[strallc:3731567] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fca398b91cb]
[strallc:3731567] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fca398bf183]
[strallc:3731567] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fca398c1093]
[strallc:3731567] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fca398c1c57]
[strallc:3731567] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55ac2f26a90f]
[strallc:3731567] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fca38629d90]
[strallc:3731567] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fca38629e40]
[strallc:3731567] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55ac2f26aa05]
[strallc:3731567] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 20 04:17 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runElectroelasticUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.64e-06)

Running unit tests ...

[strallc:3731574] *** Process received signal ***
[strallc:3731574] Signal: Floating point exception (8)
[strallc:3731574] Signal code: Invalid floating point operation (7)
[strallc:3731574] Failing at address: 0x7fd9f4d48120
[strallc:3731574] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd9fa042520]
[strallc:3731574] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd9f4d48120]
[strallc:3731574] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd9f4cc8c1a]
[strallc:3731574] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd9f4d683e3]
[strallc:3731574] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd9f4a64a13]
[strallc:3731574] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd9f4b20ce5]
[strallc:3731574] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd9f50f02c3]
[strallc:3731574] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd9f50f97f9]
[strallc:3731574] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd9f509a628]
[strallc:3731574] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd9f509dc2d]
[strallc:3731574] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd9f509dea9]
[strallc:3731574] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd9fab96d23]
[strallc:3731574] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd9fb13248f]
[strallc:3731574] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd9fb141d75]
[strallc:3731574] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fda03c5bda5]
[strallc:3731574] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fda03c5c285]
[strallc:3731574] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x5587ac97bed3]
[strallc:3731574] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fda03c281cb]
[strallc:3731574] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fda03c2e183]
[strallc:3731574] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fda03c30093]
[strallc:3731574] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fda03c30c57]
[strallc:3731574] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5587ac979f5f]
[strallc:3731574] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd9fa029d90]
[strallc:3731574] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd9fa029e40]
[strallc:3731574] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5587ac97a055]
[strallc:3731574] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 20 04:17 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.85e-06)

Running unit tests ...

[strallc:3731581] *** Process received signal ***
[strallc:3731581] Signal: Floating point exception (8)
[strallc:3731581] Signal code: Invalid floating point operation (7)
[strallc:3731581] Failing at address: 0x7fa8b5b48120
[strallc:3731581] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa8bae42520]
[strallc:3731581] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa8b5b48120]
[strallc:3731581] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa8b5ac8c1a]
[strallc:3731581] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa8b5b683e3]
[strallc:3731581] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa8b5864a13]
[strallc:3731581] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa8b5920ce5]
[strallc:3731581] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa8b5ef02c3]
[strallc:3731581] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa8b5ef97f9]
[strallc:3731581] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa8b5e9a628]
[strallc:3731581] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa8b5e9dc2d]
[strallc:3731581] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa8b5e9dea9]
[strallc:3731581] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa8bbf07d23]
[strallc:3731581] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa8bbf8948f]
[strallc:3731581] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa8bbf98d75]
[strallc:3731581] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fa8c49ca540]
[strallc:3731581] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5629dafe7562]
[strallc:3731581] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa8bc0b91cb]
[strallc:3731581] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa8bc0bf183]
[strallc:3731581] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa8bc0c1093]
[strallc:3731581] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa8bc0c1c57]
[strallc:3731581] [20] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5629dafe584f]
[strallc:3731581] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa8bae29d90]
[strallc:3731581] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa8bae29e40]
[strallc:3731581] [23] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5629dafe5945]
[strallc:3731581] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.23 sec
----------------------------------------------------------
Test Failed.
"runSolutionFunctionUnitTests" end time: Dec 20 04:17 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 20 04:17 MST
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
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000041 s

TachoSolver: Release
====================
[Passed] (0.000621 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000188 sec)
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
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000005 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.000159 sec)
[strallc:3731588] *** Process received signal ***
[strallc:3731588] Signal: Floating point exception (8)
[strallc:3731588] Signal code: Invalid floating point operation (7)
[strallc:3731588] Failing at address: 0x7f6e68748120
[strallc:3731588] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6e6dc42520]
[strallc:3731588] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6e68748120]
[strallc:3731588] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6e686c8c1a]
[strallc:3731588] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6e687683e3]
[strallc:3731588] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6e68464a13]
[strallc:3731588] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6e68520ce5]
[strallc:3731588] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6e68af02c3]
[strallc:3731588] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6e68af97f9]
[strallc:3731588] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6e68a9a628]
[strallc:3731588] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6e68a9dc2d]
[strallc:3731588] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6e68a9dea9]
[strallc:3731588] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6e6e2afd23]
[strallc:3731588] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6e6ed7848f]
[strallc:3731588] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6e6ed87d75]
[strallc:3731588] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6e78373da5]
[strallc:3731588] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6e78374285]
[strallc:3731588] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55cc01c73b56]
[strallc:3731588] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6e6ede01cb]
[strallc:3731588] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6e6ede6183]
[strallc:3731588] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6e6ede8093]
[strallc:3731588] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6e6ede8c57]
[strallc:3731588] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55cc01c65fff]
[strallc:3731588] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6e6dc29d90]
[strallc:3731588] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6e6dc29e40]
[strallc:3731588] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55cc01c660f5]
[strallc:3731588] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 20 04:17 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.03e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.0005 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000123 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000238 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000112 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (6.35e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (5.71e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (5.51e-05 sec)
[strallc:3731595] *** Process received signal ***
[strallc:3731595] Signal: Floating point exception (8)
[strallc:3731595] Signal code: Invalid floating point operation (7)
[strallc:3731595] Failing at address: 0x7fa851748120
[strallc:3731595] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa857042520]
[strallc:3731595] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa851748120]
[strallc:3731595] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa8516c8c1a]
[strallc:3731595] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa8517683e3]
[strallc:3731595] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa851464a13]
[strallc:3731595] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa851520ce5]
[strallc:3731595] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa851af02c3]
[strallc:3731595] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa851af97f9]
[strallc:3731595] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa851a9a628]
[strallc:3731595] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa851a9dc2d]
[strallc:3731595] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa851a9dea9]
[strallc:3731595] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa85882ed23]
[strallc:3731595] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa8588b048f]
[strallc:3731595] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa8588bfd75]
[strallc:3731595] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa8612fada5]
[strallc:3731595] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa8612fb285]
[strallc:3731595] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56496b455ca8]
[strallc:3731595] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa8589e01cb]
[strallc:3731595] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa8589e6183]
[strallc:3731595] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa8589e8093]
[strallc:3731595] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa8589e8c57]
[strallc:3731595] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x56496b44ce1f]
[strallc:3731595] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa857029d90]
[strallc:3731595] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa857029e40]
[strallc:3731595] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x56496b44cf15]
[strallc:3731595] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 20 04:17 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.15e-06)

Running unit tests ...

[strallc:3731602] *** Process received signal ***
[strallc:3731602] Signal: Floating point exception (8)
[strallc:3731602] Signal code: Invalid floating point operation (7)
[strallc:3731602] Failing at address: 0x7f7563748120
[strallc:3731602] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7569042520]
[strallc:3731602] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7563748120]
[strallc:3731602] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f75636c8c1a]
[strallc:3731602] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f75637683e3]
[strallc:3731602] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7563464a13]
[strallc:3731602] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7563520ce5]
[strallc:3731602] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7563af02c3]
[strallc:3731602] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7563af97f9]
[strallc:3731602] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7563a9a628]
[strallc:3731602] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7563a9dc2d]
[strallc:3731602] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7563a9dea9]
[strallc:3731602] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f756a83bd23]
[strallc:3731602] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f756a8b048f]
[strallc:3731602] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f756a8bfd75]
[strallc:3731602] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f757338dda5]
[strallc:3731602] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f757338e285]
[strallc:3731602] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x56326441980f]
[strallc:3731602] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f756a9e01cb]
[strallc:3731602] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f756a9e6183]
[strallc:3731602] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f756a9e8093]
[strallc:3731602] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f756a9e8c57]
[strallc:3731602] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x563264415d5f]
[strallc:3731602] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7569029d90]
[strallc:3731602] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7569029e40]
[strallc:3731602] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x563264415e55]
[strallc:3731602] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.22 sec
----------------------------------------------------------
Test Failed.
"runMultipointConstraintUnitTests" end time: Dec 20 04:17 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.54e-06)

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
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000043 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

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

TachoSolver: Release
====================
[Passed] (0.00842 sec)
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
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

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
[Passed] (0.00505 sec)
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
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000110 s
             total time spent:                                  0.000126 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000090 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000019 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000078 s
             total time spent:                                  0.000093 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000087 s
             total time spent:                                  0.000102 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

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
             total time spent:                                  0.000008 s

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
[Passed] (0.0377 sec)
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
[Passed] (0.0047 sec)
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
[Passed] (0.00395 sec)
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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000008 s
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
             total time spent:                                  0.000030 s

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
             total time spent:                                  0.000031 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.510462e-12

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
             time for numeric solve:                            0.000006 s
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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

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
             time for numeric solve:                            0.000006 s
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
             time for numeric solve:                            0.000006 s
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
             time for numeric solve:                            0.000006 s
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
[Passed] (0.0195 sec)

Total Time: 0.0794 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.34 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 20 04:17 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.7e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.97e-05 sec)
[strallc:3731616] *** Process received signal ***
[strallc:3731616] Signal: Floating point exception (8)
[strallc:3731616] Signal code: Invalid floating point operation (7)
[strallc:3731616] Failing at address: 0x7fb978348120
[strallc:3731616] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb97d642520]
[strallc:3731616] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb978348120]
[strallc:3731616] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb9782c8c1a]
[strallc:3731616] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb9783683e3]
[strallc:3731616] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb978064a13]
[strallc:3731616] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb978120ce5]
[strallc:3731616] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb9786f02c3]
[strallc:3731616] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb9786f97f9]
[strallc:3731616] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb97869a628]
[strallc:3731616] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb97869dc2d]
[strallc:3731616] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb97869dea9]
[strallc:3731616] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb97dcafd23]
[strallc:3731616] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb97e73148f]
[strallc:3731616] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb97e740d75]
[strallc:3731616] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb9870c3da5]
[strallc:3731616] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb9870c4285]
[strallc:3731616] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x559bb096b5cb]
[strallc:3731616] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb97e7de1cb]
[strallc:3731616] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb97e7e4183]
[strallc:3731616] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb97e7e6093]
[strallc:3731616] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb97e7e6c57]
[strallc:3731616] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x559bb095b29f]
[strallc:3731616] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb97d629d90]
[strallc:3731616] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb97d629e40]
[strallc:3731616] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x559bb095b395]
[strallc:3731616] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 20 04:17 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.39e-06)

Running unit tests ...

[strallc:3731623] *** Process received signal ***
[strallc:3731623] Signal: Floating point exception (8)
[strallc:3731623] Signal code: Invalid floating point operation (7)
[strallc:3731623] Failing at address: 0x7f9510548120
[strallc:3731623] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9515842520]
[strallc:3731623] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9510548120]
[strallc:3731623] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f95104c8c1a]
[strallc:3731623] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f95105683e3]
[strallc:3731623] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9510264a13]
[strallc:3731623] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9510320ce5]
[strallc:3731623] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95108f02c3]
[strallc:3731623] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95108f97f9]
[strallc:3731623] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f951089a628]
[strallc:3731623] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f951089dc2d]
[strallc:3731623] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f951089dea9]
[strallc:3731623] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9516396d23]
[strallc:3731623] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f951693248f]
[strallc:3731623] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9516941d75]
[strallc:3731623] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f951f452da5]
[strallc:3731623] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f951f453285]
[strallc:3731623] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56351c1eb828]
[strallc:3731623] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f951f41f1cb]
[strallc:3731623] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f951f425183]
[strallc:3731623] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f951f427093]
[strallc:3731623] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f951f427c57]
[strallc:3731623] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x56351c1cdb2f]
[strallc:3731623] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9515829d90]
[strallc:3731623] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9515829e40]
[strallc:3731623] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x56351c1cdc25]
[strallc:3731623] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 20 04:17 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:3731630] *** Process received signal ***
[strallc:3731630] Signal: Floating point exception (8)
[strallc:3731630] Signal code: Invalid floating point operation (7)
[strallc:3731630] Failing at address: 0x7fabbb148120
[strallc:3731630] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fabc0a42520]
[strallc:3731630] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fabbb148120]
[strallc:3731630] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fabbb0c8c1a]
[strallc:3731630] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fabbb1683e3]
[strallc:3731630] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fabbae64a13]
[strallc:3731630] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-25o3tdh55xjn4z4v6a5aupb4x4avpvs6/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fabbaf20ce5]
[strallc:3731630] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fabbb4f02c3]
[strallc:3731630] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fabbb4f97f9]
[strallc:3731630] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fabbb49a628]
[strallc:3731630] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fabbb49dc2d]
[strallc:3731630] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-dinyighn4b5r6r3bis2tmywaqvgausw7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fabbb49dea9]
[strallc:3731630] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libexodus.so.14(ex_create_int+0x83)[0x7fabc1566d23]
[strallc:3731630] [12] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fabc15e848f]
[strallc:3731630] [13] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fabc15f7d75]
[strallc:3731630] [14] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fabcac15da5]
[strallc:3731630] [15] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fabcac16285]
[strallc:3731630] [16] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55df579e3033]
[strallc:3731630] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fabcabe21cb]
[strallc:3731630] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fabcabe8183]
[strallc:3731630] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fabcabea093]
[strallc:3731630] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-2zmo5sxn5lkix5m364ks5uu26h5fjozx/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fabcabeac57]
[strallc:3731630] [21] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55df579dabef]
[strallc:3731630] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fabc0a29d90]
[strallc:3731630] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fabc0a29e40]
[strallc:3731630] [24] /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55df579dace5]
[strallc:3731630] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 20 04:17 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runTachoSolverUnitTests" start time: Dec 20 04:17 MST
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

ExternalInterface:: analyze time 2.7946e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 9.135e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000073 s

ExternalInterface:: factorize time 9.0046e-05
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
             time for extra work e.g.,copy rhs:                 0.000001 s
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

tacho:: solve time (10) = 0.000229869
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

tacho:: solve time (10) = 0.000185102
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

ExternalInterface:: analyze time 1.3267e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.558e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000043 s

ExternalInterface:: factorize time 5.9555e-05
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

tacho:: solve time (10) = 0.000180406
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000008 s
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

tacho:: solve time (10) = 0.000174875
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00116 sec)

Total Time: 0.00124 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 20 04:17 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-eyqha3amngtj4miibgefc36ss5l4mydq/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests
"runMeshMapUnitTests" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.68e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0143 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00643 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00306 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00541 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.33e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.95e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00351 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00348 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00322 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00122 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00372 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00346 sec)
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
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.212 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.19 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.5 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[35214,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.76 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 20 04:17 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-6nm2zea/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 20 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000112 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.8e-05 sec)

Total Time: 0.000613 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 20 04:17 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 20 04:17 MST
