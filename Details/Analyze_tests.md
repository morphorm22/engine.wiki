Start testing: Dec 01 04:13 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.4e-06)

Running unit tests ...

[strallc:2747043] *** Process received signal ***
[strallc:2747043] Signal: Floating point exception (8)
[strallc:2747043] Signal code: Invalid floating point operation (7)
[strallc:2747043] Failing at address: 0x7fe9c3348120
[strallc:2747043] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe9c8642520]
[strallc:2747043] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe9c3348120]
[strallc:2747043] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe9c32c8c1a]
[strallc:2747043] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe9c33683e3]
[strallc:2747043] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe9c3064a13]
[strallc:2747043] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe9c3120ce5]
[strallc:2747043] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe9c36f02c3]
[strallc:2747043] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe9c36f97f9]
[strallc:2747043] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe9c369a628]
[strallc:2747043] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe9c369dc2d]
[strallc:2747043] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe9c369dea9]
[strallc:2747043] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe9c8d96d23]
[strallc:2747043] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe9c971a48f]
[strallc:2747043] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe9c9729d75]
[strallc:2747043] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe9d2053da5]
[strallc:2747043] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe9d2054285]
[strallc:2747043] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x5610fb4ba796]
[strallc:2747043] [17] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5610fb4bc1ad]
[strallc:2747043] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe9d1ef91cb]
[strallc:2747043] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe9d1eff183]
[strallc:2747043] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe9d1f01093]
[strallc:2747043] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe9d1f01c57]
[strallc:2747043] [22] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5610fb492b7f]
[strallc:2747043] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe9c8629d90]
[strallc:2747043] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe9c8629e40]
[strallc:2747043] [25] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5610fb492c75]
[strallc:2747043] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 01 04:13 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runBLASUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.41e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.3e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.8e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.84e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (6.25e-06 sec)
[strallc:2747050] *** Process received signal ***
[strallc:2747050] Signal: Floating point exception (8)
[strallc:2747050] Signal code: Invalid floating point operation (7)
[strallc:2747050] Failing at address: 0x7f9d5ff48120
[strallc:2747050] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9d6ec42520]
[strallc:2747050] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9d5ff48120]
[strallc:2747050] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9d5fec8c1a]
[strallc:2747050] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9d5ff683e3]
[strallc:2747050] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9d5fc64a13]
[strallc:2747050] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9d5fd20ce5]
[strallc:2747050] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9d602b52c3]
[strallc:2747050] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9d602be7f9]
[strallc:2747050] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9d6025f628]
[strallc:2747050] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9d60262c2d]
[strallc:2747050] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9d60262ea9]
[strallc:2747050] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9d6f263d23]
[strallc:2747050] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9d6fe9248f]
[strallc:2747050] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9d6fea1d75]
[strallc:2747050] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9d7001ada5]
[strallc:2747050] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9d7001b285]
[strallc:2747050] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55f695f4cca8]
[strallc:2747050] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9d6ffe71cb]
[strallc:2747050] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9d6ffed183]
[strallc:2747050] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9d6ffef093]
[strallc:2747050] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9d6ffefc57]
[strallc:2747050] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BLASUnitTests(main+0x4f)[0x55f695f4a9af]
[strallc:2747050] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9d6ec29d90]
[strallc:2747050] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9d6ec29e40]
[strallc:2747050] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BLASUnitTests(_start+0x25)[0x55f695f4aaa5]
[strallc:2747050] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 01 04:13 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runElectroThermalUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.31e-06)

Running unit tests ...

[strallc:2747057] *** Process received signal ***
[strallc:2747057] Signal: Floating point exception (8)
[strallc:2747057] Signal code: Invalid floating point operation (7)
[strallc:2747057] Failing at address: 0x7f3ed5548120
[strallc:2747057] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3eda842520]
[strallc:2747057] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3ed5548120]
[strallc:2747057] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3ed54c8c1a]
[strallc:2747057] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3ed55683e3]
[strallc:2747057] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3ed5264a13]
[strallc:2747057] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3ed5320ce5]
[strallc:2747057] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3ed58f02c3]
[strallc:2747057] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3ed58f97f9]
[strallc:2747057] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3ed589a628]
[strallc:2747057] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3ed589dc2d]
[strallc:2747057] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3ed589dea9]
[strallc:2747057] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3edaf96d23]
[strallc:2747057] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3edb98948f]
[strallc:2747057] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3edb998d75]
[strallc:2747057] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3ee42c4da5]
[strallc:2747057] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3ee42c5285]
[strallc:2747057] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x561273608712]
[strallc:2747057] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3edbab91cb]
[strallc:2747057] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3edbabf183]
[strallc:2747057] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3edbac1093]
[strallc:2747057] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3edbac1c57]
[strallc:2747057] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x56127360644f]
[strallc:2747057] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3eda829d90]
[strallc:2747057] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3eda829e40]
[strallc:2747057] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x561273606545]
[strallc:2747057] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 01 04:13 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.5e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000391 sec)
[strallc:2747064] *** Process received signal ***
[strallc:2747064] Signal: Floating point exception (8)
[strallc:2747064] Signal code: Invalid floating point operation (7)
[strallc:2747064] Failing at address: 0x7fe4c6d48120
[strallc:2747064] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe4cc042520]
[strallc:2747064] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe4c6d48120]
[strallc:2747064] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe4c6cc8c1a]
[strallc:2747064] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe4c6d683e3]
[strallc:2747064] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe4c6a64a13]
[strallc:2747064] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe4c6b20ce5]
[strallc:2747064] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe4c70f02c3]
[strallc:2747064] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe4c70f97f9]
[strallc:2747064] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe4c709a628]
[strallc:2747064] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe4c709dc2d]
[strallc:2747064] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe4c709dea9]
[strallc:2747064] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe4cc6afd23]
[strallc:2747064] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe4cd13548f]
[strallc:2747064] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe4cd144d75]
[strallc:2747064] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe4d59c6da5]
[strallc:2747064] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe4d59c7285]
[strallc:2747064] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x557df83bbd6e]
[strallc:2747064] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe4cd1e01cb]
[strallc:2747064] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe4cd1e6183]
[strallc:2747064] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe4cd1e8093]
[strallc:2747064] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe4cd1e8c57]
[strallc:2747064] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x557df83b78df]
[strallc:2747064] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe4cc029d90]
[strallc:2747064] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe4cc029e40]
[strallc:2747064] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x557df83b79d5]
[strallc:2747064] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 01 04:13 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.2e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00018 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000129 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.09e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (7.87e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.07e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.8e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.83e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.95e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.92e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.33e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.58e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.0002 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.24e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.59e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.28e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.6e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.57e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.08e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.61e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.03e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (5.92e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.88e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5.8e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (5.79e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (5.8e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (5.86e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (5.78e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (5.83e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (5.76e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (5.77e-05 sec)

Total Time: 0.00234 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 01 04:13 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000231 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.04e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000197 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00154 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000159 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00152 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000144 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000368 sec)

Total Time: 0.00434 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 01 04:13 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runMaterialBasisUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.58e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000418 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000139 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000129 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000137 sec)

Total Time: 0.000958 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 01 04:13 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runReadDataUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.98e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (1.14e-05 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (1.13e-05 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (2.31e-05 sec)
[strallc:2747092] *** Process received signal ***
[strallc:2747092] Signal: Floating point exception (8)
[strallc:2747092] Signal code: Invalid floating point operation (7)
[strallc:2747092] Failing at address: 0x7ff7d1f48120
[strallc:2747092] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff7d7242520]
[strallc:2747092] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff7d1f48120]
[strallc:2747092] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff7d1ec8c1a]
[strallc:2747092] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff7d1f683e3]
[strallc:2747092] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff7d1c64a13]
[strallc:2747092] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff7d1d20ce5]
[strallc:2747092] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff7d22f02c3]
[strallc:2747092] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff7d22f97f9]
[strallc:2747092] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff7d229a628]
[strallc:2747092] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff7d229dc2d]
[strallc:2747092] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff7d229dea9]
[strallc:2747092] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff7d7996d23]
[strallc:2747092] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff7d834048f]
[strallc:2747092] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff7d834fd75]
[strallc:2747092] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff7e0b53da5]
[strallc:2747092] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff7e0b54285]
[strallc:2747092] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x557962dd5927]
[strallc:2747092] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff7e0b201cb]
[strallc:2747092] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff7e0b26183]
[strallc:2747092] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff7e0b28093]
[strallc:2747092] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff7e0b28c57]
[strallc:2747092] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ReadDataUnitTests(main+0x4f)[0x557962dd157f]
[strallc:2747092] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff7d7229d90]
[strallc:2747092] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff7d7229e40]
[strallc:2747092] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ReadDataUnitTests(_start+0x25)[0x557962dd1675]
[strallc:2747092] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 01 04:13 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.72e-06)

Running unit tests ...

[strallc:2747099] *** Process received signal ***
[strallc:2747099] Signal: Floating point exception (8)
[strallc:2747099] Signal code: Invalid floating point operation (7)
[strallc:2747099] Failing at address: 0x7ff582348120
[strallc:2747099] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff587642520]
[strallc:2747099] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff582348120]
[strallc:2747099] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff5822c8c1a]
[strallc:2747099] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff5823683e3]
[strallc:2747099] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff582064a13]
[strallc:2747099] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff582120ce5]
[strallc:2747099] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff5826f02c3]
[strallc:2747099] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff5826f97f9]
[strallc:2747099] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff58269a628]
[strallc:2747099] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff58269dc2d]
[strallc:2747099] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff58269dea9]
[strallc:2747099] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff588714d23]
[strallc:2747099] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff58879b48f]
[strallc:2747099] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff5887aad75]
[strallc:2747099] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff5911bcda5]
[strallc:2747099] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff5911bd285]
[strallc:2747099] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x556bdf1b6b82]
[strallc:2747099] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff5911891cb]
[strallc:2747099] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff59118f183]
[strallc:2747099] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff591191093]
[strallc:2747099] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff591191c57]
[strallc:2747099] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x556bdf1b43df]
[strallc:2747099] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff587629d90]
[strallc:2747099] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff587629e40]
[strallc:2747099] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x556bdf1b44d5]
[strallc:2747099] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 01 04:13 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runElementUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.32e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.03e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.09e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.15e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.04e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.34e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.65e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.23e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.01e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.17e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.87e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.81e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.47e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (7.09e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000228 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000266 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2.01e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.22e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.74e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (5.1e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.83e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000186 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.59e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.02e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.54e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.35e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.83e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.17e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.74e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.72e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.8e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.15e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.28e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.25e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.65e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.82e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.33e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.52e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.01e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.24e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.83e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.94e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.75e-05 sec)
[strallc:2747106] *** Process received signal ***
[strallc:2747106] Signal: Floating point exception (8)
[strallc:2747106] Signal code: Invalid floating point operation (7)
[strallc:2747106] Failing at address: 0x7fed88148120
[strallc:2747106] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fed96442520]
[strallc:2747106] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fed88148120]
[strallc:2747106] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fed880c8c1a]
[strallc:2747106] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fed881683e3]
[strallc:2747106] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fed87e64a13]
[strallc:2747106] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fed87f20ce5]
[strallc:2747106] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fed884b52c3]
[strallc:2747106] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fed884be7f9]
[strallc:2747106] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fed8845f628]
[strallc:2747106] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fed88462c2d]
[strallc:2747106] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fed88462ea9]
[strallc:2747106] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7fed96692d23]
[strallc:2747106] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fed96f8648f]
[strallc:2747106] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fed96f95d75]
[strallc:2747106] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fed9731cda5]
[strallc:2747106] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fed9731d285]
[strallc:2747106] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562a873479a8]
[strallc:2747106] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fed971c21cb]
[strallc:2747106] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fed971c8183]
[strallc:2747106] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fed971ca093]
[strallc:2747106] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fed971cac57]
[strallc:2747106] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElementUnitTests(main+0x4f)[0x562a8731de9f]
[strallc:2747106] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fed96429d90]
[strallc:2747106] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fed96429e40]
[strallc:2747106] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElementUnitTests(_start+0x25)[0x562a8731df95]
[strallc:2747106] *** End of error message ***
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
"runElementUnitTests" end time: Dec 01 04:13 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000598 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000158 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.16e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.66e-05 sec)

Total Time: 0.000965 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 01 04:13 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runTensorNormUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.67e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000373 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000133 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.000757 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 01 04:13 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.1e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.16e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.33e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.4e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.62e-06 sec)

Total Time: 0.000123 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 01 04:13 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runThermostaticUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.29e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000224 sec)
[strallc:2747134] *** Process received signal ***
[strallc:2747134] Signal: Floating point exception (8)
[strallc:2747134] Signal code: Invalid floating point operation (7)
[strallc:2747134] Failing at address: 0x7f44e8148120
[strallc:2747134] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f44ed442520]
[strallc:2747134] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f44e8148120]
[strallc:2747134] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f44e80c8c1a]
[strallc:2747134] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f44e81683e3]
[strallc:2747134] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f44e7e64a13]
[strallc:2747134] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f44e7f20ce5]
[strallc:2747134] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f44e84f02c3]
[strallc:2747134] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f44e84f97f9]
[strallc:2747134] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f44e849a628]
[strallc:2747134] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f44e849dc2d]
[strallc:2747134] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f44e849dea9]
[strallc:2747134] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f44edaafd23]
[strallc:2747134] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f44ee53948f]
[strallc:2747134] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f44ee548d75]
[strallc:2747134] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f44f6dd3da5]
[strallc:2747134] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f44f6dd4285]
[strallc:2747134] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5556b7c63c78]
[strallc:2747134] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f44ee5e01cb]
[strallc:2747134] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f44ee5e6183]
[strallc:2747134] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f44ee5e8093]
[strallc:2747134] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f44ee5e8c57]
[strallc:2747134] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5556b7c531ef]
[strallc:2747134] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f44ed429d90]
[strallc:2747134] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f44ed429e40]
[strallc:2747134] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5556b7c532e5]
[strallc:2747134] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 01 04:13 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runElastostaticUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.3e-06)

Running unit tests ...

[strallc:2747141] *** Process received signal ***
[strallc:2747141] Signal: Floating point exception (8)
[strallc:2747141] Signal code: Invalid floating point operation (7)
[strallc:2747141] Failing at address: 0x7f2304f48120
[strallc:2747141] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f230a242520]
[strallc:2747141] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2304f48120]
[strallc:2747141] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2304ec8c1a]
[strallc:2747141] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2304f683e3]
[strallc:2747141] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2304c64a13]
[strallc:2747141] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2304d20ce5]
[strallc:2747141] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f23052f02c3]
[strallc:2747141] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f23052f97f9]
[strallc:2747141] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f230529a628]
[strallc:2747141] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f230529dc2d]
[strallc:2747141] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f230529dea9]
[strallc:2747141] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f230a8afd23]
[strallc:2747141] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f230b35848f]
[strallc:2747141] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f230b367d75]
[strallc:2747141] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2313befda5]
[strallc:2747141] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2313bf0285]
[strallc:2747141] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x562b3ad27323]
[strallc:2747141] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f230b3e01cb]
[strallc:2747141] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f230b3e6183]
[strallc:2747141] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f230b3e8093]
[strallc:2747141] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f230b3e8c57]
[strallc:2747141] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticUnitTests(main+0x4f)[0x562b3ad1711f]
[strallc:2747141] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f230a229d90]
[strallc:2747141] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f230a229e40]
[strallc:2747141] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticUnitTests(_start+0x25)[0x562b3ad17215]
[strallc:2747141] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 01 04:13 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.96e-06)

Running unit tests ...

[strallc:2747148] *** Process received signal ***
[strallc:2747148] Signal: Floating point exception (8)
[strallc:2747148] Signal code: Invalid floating point operation (7)
[strallc:2747148] Failing at address: 0x7f51ffd48120
[strallc:2747148] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5205042520]
[strallc:2747148] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f51ffd48120]
[strallc:2747148] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f51ffcc8c1a]
[strallc:2747148] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f51ffd683e3]
[strallc:2747148] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f51ffa64a13]
[strallc:2747148] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f51ffb20ce5]
[strallc:2747148] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f52000f02c3]
[strallc:2747148] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f52000f97f9]
[strallc:2747148] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f520009a628]
[strallc:2747148] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f520009dc2d]
[strallc:2747148] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f520009dea9]
[strallc:2747148] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5205789d23]
[strallc:2747148] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f520610148f]
[strallc:2747148] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5206110d75]
[strallc:2747148] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f520ea41da5]
[strallc:2747148] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f520ea42285]
[strallc:2747148] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55a17d1e4273]
[strallc:2747148] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f520e8e71cb]
[strallc:2747148] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f520e8ed183]
[strallc:2747148] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f520e8ef093]
[strallc:2747148] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f520e8efc57]
[strallc:2747148] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55a17d1cf95f]
[strallc:2747148] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5205029d90]
[strallc:2747148] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5205029e40]
[strallc:2747148] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55a17d1cfa55]
[strallc:2747148] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 01 04:13 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runThermoelasticUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.16e-06)

Running unit tests ...

[strallc:2747155] *** Process received signal ***
[strallc:2747155] Signal: Floating point exception (8)
[strallc:2747155] Signal code: Invalid floating point operation (7)
[strallc:2747155] Failing at address: 0x7f4622548120
[strallc:2747155] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4627842520]
[strallc:2747155] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4622548120]
[strallc:2747155] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f46224c8c1a]
[strallc:2747155] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f46225683e3]
[strallc:2747155] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4622264a13]
[strallc:2747155] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4622320ce5]
[strallc:2747155] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f46228f02c3]
[strallc:2747155] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f46228f97f9]
[strallc:2747155] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f462289a628]
[strallc:2747155] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f462289dc2d]
[strallc:2747155] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f462289dea9]
[strallc:2747155] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4627f96d23]
[strallc:2747155] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f462893c48f]
[strallc:2747155] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f462894bd75]
[strallc:2747155] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f4631275540]
[strallc:2747155] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55de02272c89]
[strallc:2747155] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f463111d1cb]
[strallc:2747155] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4631123183]
[strallc:2747155] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4631125093]
[strallc:2747155] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4631125c57]
[strallc:2747155] [20] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55de0226f90f]
[strallc:2747155] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4627829d90]
[strallc:2747155] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4627829e40]
[strallc:2747155] [23] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55de0226fa05]
[strallc:2747155] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 01 04:13 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runAugLagStressUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8.67e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000101 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (6.47e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (8.83e-05 sec)
[strallc:2747162] *** Process received signal ***
[strallc:2747162] Signal: Floating point exception (8)
[strallc:2747162] Signal code: Invalid floating point operation (7)
[strallc:2747162] Failing at address: 0x7f29abb48120
[strallc:2747162] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f29b1442520]
[strallc:2747162] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f29abb48120]
[strallc:2747162] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f29abac8c1a]
[strallc:2747162] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f29abb683e3]
[strallc:2747162] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f29ab864a13]
[strallc:2747162] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f29ab920ce5]
[strallc:2747162] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f29abef02c3]
[strallc:2747162] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f29abef97f9]
[strallc:2747162] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f29abe9a628]
[strallc:2747162] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f29abe9dc2d]
[strallc:2747162] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f29abe9dea9]
[strallc:2747162] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f29b2c49d23]
[strallc:2747162] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f29b2cd048f]
[strallc:2747162] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f29b2cdfd75]
[strallc:2747162] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f29bb608da5]
[strallc:2747162] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f29bb609285]
[strallc:2747162] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561ea2bd5138]
[strallc:2747162] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f29b2de01cb]
[strallc:2747162] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f29b2de6183]
[strallc:2747162] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f29b2de8093]
[strallc:2747162] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f29b2de8c57]
[strallc:2747162] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressUnitTests(main+0x4f)[0x561ea2bcb79f]
[strallc:2747162] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f29b1429d90]
[strallc:2747162] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f29b1429e40]
[strallc:2747162] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressUnitTests(_start+0x25)[0x561ea2bcb895]
[strallc:2747162] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 01 04:13 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runElectrostaticsUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.34e-06)

Running unit tests ...

[strallc:2747169] *** Process received signal ***
[strallc:2747169] Signal: Floating point exception (8)
[strallc:2747169] Signal code: Invalid floating point operation (7)
[strallc:2747169] Failing at address: 0x7ff57ab48120
[strallc:2747169] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff57fe42520]
[strallc:2747169] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff57ab48120]
[strallc:2747169] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff57aac8c1a]
[strallc:2747169] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff57ab683e3]
[strallc:2747169] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff57a864a13]
[strallc:2747169] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff57a920ce5]
[strallc:2747169] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff57aef02c3]
[strallc:2747169] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff57aef97f9]
[strallc:2747169] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff57ae9a628]
[strallc:2747169] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff57ae9dc2d]
[strallc:2747169] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff57ae9dea9]
[strallc:2747169] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff5804afd23]
[strallc:2747169] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff580f3948f]
[strallc:2747169] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff580f48d75]
[strallc:2747169] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff5897cada5]
[strallc:2747169] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff5897cb285]
[strallc:2747169] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5622b1af9748]
[strallc:2747169] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff580fe01cb]
[strallc:2747169] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff580fe6183]
[strallc:2747169] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff580fe8093]
[strallc:2747169] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff580fe8c57]
[strallc:2747169] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5622b1af490f]
[strallc:2747169] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff57fe29d90]
[strallc:2747169] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff57fe29e40]
[strallc:2747169] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5622b1af4a05]
[strallc:2747169] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 01 04:13 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runElectroelasticUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.11e-06)

Running unit tests ...

[strallc:2747176] *** Process received signal ***
[strallc:2747176] Signal: Floating point exception (8)
[strallc:2747176] Signal code: Invalid floating point operation (7)
[strallc:2747176] Failing at address: 0x7f2c36b48120
[strallc:2747176] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2c3be42520]
[strallc:2747176] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2c36b48120]
[strallc:2747176] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2c36ac8c1a]
[strallc:2747176] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2c36b683e3]
[strallc:2747176] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2c36864a13]
[strallc:2747176] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2c36920ce5]
[strallc:2747176] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2c36ef02c3]
[strallc:2747176] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2c36ef97f9]
[strallc:2747176] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2c36e9a628]
[strallc:2747176] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2c36e9dc2d]
[strallc:2747176] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2c36e9dea9]
[strallc:2747176] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2c3c996d23]
[strallc:2747176] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2c4589948f]
[strallc:2747176] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2c458a8d75]
[strallc:2747176] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2c45979da5]
[strallc:2747176] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2c4597a285]
[strallc:2747176] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x560252984ed3]
[strallc:2747176] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2c459461cb]
[strallc:2747176] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2c4594c183]
[strallc:2747176] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2c4594e093]
[strallc:2747176] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2c4594ec57]
[strallc:2747176] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x560252982f5f]
[strallc:2747176] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2c3be29d90]
[strallc:2747176] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2c3be29e40]
[strallc:2747176] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x560252983055]
[strallc:2747176] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 01 04:13 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

[strallc:2747183] *** Process received signal ***
[strallc:2747183] Signal: Floating point exception (8)
[strallc:2747183] Signal code: Invalid floating point operation (7)
[strallc:2747183] Failing at address: 0x7f1414948120
[strallc:2747183] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1419c42520]
[strallc:2747183] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1414948120]
[strallc:2747183] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f14148c8c1a]
[strallc:2747183] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f14149683e3]
[strallc:2747183] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1414664a13]
[strallc:2747183] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1414720ce5]
[strallc:2747183] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1414cf02c3]
[strallc:2747183] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1414cf97f9]
[strallc:2747183] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1414c9a628]
[strallc:2747183] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1414c9dc2d]
[strallc:2747183] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1414c9dea9]
[strallc:2747183] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f141a396d23]
[strallc:2747183] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f141ad2048f]
[strallc:2747183] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f141ad2fd75]
[strallc:2747183] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f142366f540]
[strallc:2747183] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55a8503df562]
[strallc:2747183] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f14235171cb]
[strallc:2747183] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f142351d183]
[strallc:2747183] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f142351f093]
[strallc:2747183] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f142351fc57]
[strallc:2747183] [20] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55a8503dd84f]
[strallc:2747183] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1419c29d90]
[strallc:2747183] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1419c29e40]
[strallc:2747183] [23] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55a8503dd945]
[strallc:2747183] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 01 04:13 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.32e-06)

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
             time for copying A into supernodes:                0.000805 s
             time for numeric factorization:                    0.000084 s
             total time spent:                                  0.000889 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000068 s
             total time spent:                                  0.000078 s

TachoSolver: Release
====================
[Passed] (0.00171 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000373 sec)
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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000010 s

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
[Passed] (0.000338 sec)
[strallc:2747190] *** Process received signal ***
[strallc:2747190] Signal: Floating point exception (8)
[strallc:2747190] Signal code: Invalid floating point operation (7)
[strallc:2747190] Failing at address: 0x7f0d40d48120
[strallc:2747190] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0d46242520]
[strallc:2747190] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0d40d48120]
[strallc:2747190] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0d40cc8c1a]
[strallc:2747190] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0d40d683e3]
[strallc:2747190] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0d40a64a13]
[strallc:2747190] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0d40b20ce5]
[strallc:2747190] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0d410f02c3]
[strallc:2747190] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0d410f97f9]
[strallc:2747190] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0d4109a628]
[strallc:2747190] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0d4109dc2d]
[strallc:2747190] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0d4109dea9]
[strallc:2747190] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0d468afd23]
[strallc:2747190] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0d46d4048f]
[strallc:2747190] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0d46d4fd75]
[strallc:2747190] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0d507f5da5]
[strallc:2747190] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0d507f6285]
[strallc:2747190] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x564452fa6b56]
[strallc:2747190] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0d473511cb]
[strallc:2747190] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0d47357183]
[strallc:2747190] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0d47359093]
[strallc:2747190] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0d47359c57]
[strallc:2747190] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x564452f98fff]
[strallc:2747190] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0d46229d90]
[strallc:2747190] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0d46229e40]
[strallc:2747190] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x564452f990f5]
[strallc:2747190] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 01 04:13 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.27e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000208 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.29e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000112 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.16e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.39e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.1e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (1.98e-05 sec)
[strallc:2747197] *** Process received signal ***
[strallc:2747197] Signal: Floating point exception (8)
[strallc:2747197] Signal code: Invalid floating point operation (7)
[strallc:2747197] Failing at address: 0x7f47d6d48120
[strallc:2747197] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f47dc642520]
[strallc:2747197] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f47d6d48120]
[strallc:2747197] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f47d6cc8c1a]
[strallc:2747197] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f47d6d683e3]
[strallc:2747197] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f47d6a64a13]
[strallc:2747197] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f47d6b20ce5]
[strallc:2747197] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f47d70f02c3]
[strallc:2747197] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f47d70f97f9]
[strallc:2747197] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f47d709a628]
[strallc:2747197] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f47d709dc2d]
[strallc:2747197] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f47d709dea9]
[strallc:2747197] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f47dcd96d23]
[strallc:2747197] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f47dde3148f]
[strallc:2747197] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f47dde40d75]
[strallc:2747197] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f47e66dcda5]
[strallc:2747197] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f47e66dd285]
[strallc:2747197] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c2ea673ca8]
[strallc:2747197] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f47ddeb91cb]
[strallc:2747197] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f47ddebf183]
[strallc:2747197] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f47ddec1093]
[strallc:2747197] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f47ddec1c57]
[strallc:2747197] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55c2ea66ae1f]
[strallc:2747197] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f47dc629d90]
[strallc:2747197] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f47dc629e40]
[strallc:2747197] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55c2ea66af15]
[strallc:2747197] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 01 04:13 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

[strallc:2747204] *** Process received signal ***
[strallc:2747204] Signal: Floating point exception (8)
[strallc:2747204] Signal code: Invalid floating point operation (7)
[strallc:2747204] Failing at address: 0x7f2be4748120
[strallc:2747204] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2bea042520]
[strallc:2747204] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2be4748120]
[strallc:2747204] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2be46c8c1a]
[strallc:2747204] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2be47683e3]
[strallc:2747204] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2be4464a13]
[strallc:2747204] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2be4520ce5]
[strallc:2747204] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2be4af02c3]
[strallc:2747204] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2be4af97f9]
[strallc:2747204] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2be4a9a628]
[strallc:2747204] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2be4a9dc2d]
[strallc:2747204] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2be4a9dea9]
[strallc:2747204] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2beb126d23]
[strallc:2747204] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2beb83248f]
[strallc:2747204] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2beb841d75]
[strallc:2747204] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2bf40fcda5]
[strallc:2747204] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2bf40fd285]
[strallc:2747204] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x562b36fee80f]
[strallc:2747204] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2beb1e01cb]
[strallc:2747204] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2beb1e6183]
[strallc:2747204] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2beb1e8093]
[strallc:2747204] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2beb1e8c57]
[strallc:2747204] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x562b36fead5f]
[strallc:2747204] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2bea029d90]
[strallc:2747204] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2bea029e40]
[strallc:2747204] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x562b36feae55]
[strallc:2747204] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 01 04:13 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.86e-06)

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
             time for copying A into supernodes:                0.008282 s
             time for numeric factorization:                    0.000094 s
             total time spent:                                  0.008376 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000072 s
             total time spent:                                  0.000082 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000011 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

TachoSolver: Release
====================
[Passed] (0.0187 sec)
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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

TachoSolver: Release
====================
[Passed] (0.0117 sec)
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
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000079 s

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
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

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
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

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
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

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
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000048 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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
             time for copying A into supernodes:                0.000008 s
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
             time for copying A into supernodes:                0.000008 s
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
             total time spent:                                  0.000033 s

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
             time for copying A into supernodes:                0.000008 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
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
             total time spent:                                  0.000009 s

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
[Passed] (0.00394 sec)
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
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000036 s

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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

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
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000031 s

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
[Passed] (0.0191 sec)

Total Time: 0.0828 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.33 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 01 04:13 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.69e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000136 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (5.29e-05 sec)
[strallc:2747218] *** Process received signal ***
[strallc:2747218] Signal: Floating point exception (8)
[strallc:2747218] Signal code: Invalid floating point operation (7)
[strallc:2747218] Failing at address: 0x7fe271548120
[strallc:2747218] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe276842520]
[strallc:2747218] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe271548120]
[strallc:2747218] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe2714c8c1a]
[strallc:2747218] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe2715683e3]
[strallc:2747218] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe271264a13]
[strallc:2747218] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe271320ce5]
[strallc:2747218] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe2718f02c3]
[strallc:2747218] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe2718f97f9]
[strallc:2747218] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe27189a628]
[strallc:2747218] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe27189dc2d]
[strallc:2747218] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe27189dea9]
[strallc:2747218] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe276f96d23]
[strallc:2747218] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe27792048f]
[strallc:2747218] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe27792fd75]
[strallc:2747218] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe28025eda5]
[strallc:2747218] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe28025f285]
[strallc:2747218] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55a58aeed74b]
[strallc:2747218] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe2801041cb]
[strallc:2747218] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe28010a183]
[strallc:2747218] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe28010c093]
[strallc:2747218] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe28010cc57]
[strallc:2747218] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55a58aedd29f]
[strallc:2747218] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe276829d90]
[strallc:2747218] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe276829e40]
[strallc:2747218] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55a58aedd395]
[strallc:2747218] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 01 04:13 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.47e-06)

Running unit tests ...

[strallc:2747225] *** Process received signal ***
[strallc:2747225] Signal: Floating point exception (8)
[strallc:2747225] Signal code: Invalid floating point operation (7)
[strallc:2747225] Failing at address: 0x7fb727748120
[strallc:2747225] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb72ca42520]
[strallc:2747225] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb727748120]
[strallc:2747225] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb7276c8c1a]
[strallc:2747225] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb7277683e3]
[strallc:2747225] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb727464a13]
[strallc:2747225] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb727520ce5]
[strallc:2747225] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb727af02c3]
[strallc:2747225] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb727af97f9]
[strallc:2747225] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb727a9a628]
[strallc:2747225] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb727a9dc2d]
[strallc:2747225] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb727a9dea9]
[strallc:2747225] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb72d596d23]
[strallc:2747225] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb72db3248f]
[strallc:2747225] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb72db41d75]
[strallc:2747225] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb736571da5]
[strallc:2747225] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb736572285]
[strallc:2747225] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fb755a3888]
[strallc:2747225] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb73653e1cb]
[strallc:2747225] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb736544183]
[strallc:2747225] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb736546093]
[strallc:2747225] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb736546c57]
[strallc:2747225] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55fb75585aef]
[strallc:2747225] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb72ca29d90]
[strallc:2747225] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb72ca29e40]
[strallc:2747225] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55fb75585be5]
[strallc:2747225] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 01 04:13 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

Running unit tests ...

[strallc:2747232] *** Process received signal ***
[strallc:2747232] Signal: Floating point exception (8)
[strallc:2747232] Signal code: Invalid floating point operation (7)
[strallc:2747232] Failing at address: 0x7f9517b48120
[strallc:2747232] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f951d442520]
[strallc:2747232] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9517b48120]
[strallc:2747232] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9517ac8c1a]
[strallc:2747232] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9517b683e3]
[strallc:2747232] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9517864a13]
[strallc:2747232] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-lkichsietdk6ctsx6smmbb4z2lt2p6fq/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9517920ce5]
[strallc:2747232] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9517ef02c3]
[strallc:2747232] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9517ef97f9]
[strallc:2747232] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9517e9a628]
[strallc:2747232] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9517e9dc2d]
[strallc:2747232] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orjn4isvmtpigvxnuqti3d7j3ldjt6w7/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9517e9dea9]
[strallc:2747232] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libexodus.so.14(ex_create_int+0x83)[0x7f951e596d23]
[strallc:2747232] [12] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f951ec3948f]
[strallc:2747232] [13] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f951ec48d75]
[strallc:2747232] [14] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f952766ada5]
[strallc:2747232] [15] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f952766b285]
[strallc:2747232] [16] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55ec7ae38033]
[strallc:2747232] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f95275101cb]
[strallc:2747232] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9527516183]
[strallc:2747232] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9527518093]
[strallc:2747232] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-bjf7kpxhltiapnipsrydcakfwqa2kmww/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9527518c57]
[strallc:2747232] [21] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55ec7ae2fbef]
[strallc:2747232] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f951d429d90]
[strallc:2747232] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f951d429e40]
[strallc:2747232] [24] /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55ec7ae2fce5]
[strallc:2747232] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 01 04:13 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runTachoSolverUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.32e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.1923e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 9.587e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000084 s

ExternalInterface:: factorize time 0.000107704
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000052 s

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

tacho:: solve time (10) = 0.000259326
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000003 s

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

tacho:: solve time (10) = 0.000183286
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

ExternalInterface:: analyze time 1.1685e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.769e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000053 s

ExternalInterface:: factorize time 6.9544e-05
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

tacho:: solve time (10) = 0.000212091
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000010 s

results after refactoring (numeric only) matrix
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

tacho:: solve time (10) = 0.000214365
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00134 sec)

Total Time: 0.00144 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 01 04:13 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-y4xyycaqunp3yicwvhfgfemotfysnmhj/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests
"runMeshMapUnitTests" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.4e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0147 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00685 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00289 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00527 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.33e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.92e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00357 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00344 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00329 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.0012 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00362 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00351 sec)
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
 [FAILED]  (0.00127 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00368 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.06 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.36 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[37453,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.61 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 01 04:13 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-ntp3r6f/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 01 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.2e-05 sec)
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
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (7e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000117 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.6e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.8e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000636 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 01 04:13 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 01 04:13 MST
