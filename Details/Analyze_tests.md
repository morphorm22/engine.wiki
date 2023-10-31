Start testing: Oct 31 05:51 MDT
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runPlatoMathHelpersUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.21e-06)

Running unit tests ...

[strallc:2395084] *** Process received signal ***
[strallc:2395084] Signal: Floating point exception (8)
[strallc:2395084] Signal code: Invalid floating point operation (7)
[strallc:2395084] Failing at address: 0x7f1964748120
[strallc:2395084] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1969a42520]
[strallc:2395084] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1964748120]
[strallc:2395084] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f19646c8c1a]
[strallc:2395084] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f19647683e3]
[strallc:2395084] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1964464a13]
[strallc:2395084] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1964520ce5]
[strallc:2395084] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1964af02c3]
[strallc:2395084] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1964af97f9]
[strallc:2395084] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1964a9a628]
[strallc:2395084] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1964a9dc2d]
[strallc:2395084] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1964a9dea9]
[strallc:2395084] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f196a596d23]
[strallc:2395084] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f19734b848f]
[strallc:2395084] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f19734c7d75]
[strallc:2395084] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1973598da5]
[strallc:2395084] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1973599285]
[strallc:2395084] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x564406f6e796]
[strallc:2395084] [17] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x564406f701ad]
[strallc:2395084] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f19735651cb]
[strallc:2395084] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f197356b183]
[strallc:2395084] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f197356d093]
[strallc:2395084] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f197356dc57]
[strallc:2395084] [22] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x564406f46b7f]
[strallc:2395084] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1969a29d90]
[strallc:2395084] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1969a29e40]
[strallc:2395084] [25] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x564406f46c75]
[strallc:2395084] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.17 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Oct 31 05:51 MDT
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runBLASUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.65e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.21e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (1.92e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (8.53e-06 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (3.98e-06 sec)
[strallc:2395091] *** Process received signal ***
[strallc:2395091] Signal: Floating point exception (8)
[strallc:2395091] Signal code: Invalid floating point operation (7)
[strallc:2395091] Failing at address: 0x7f3855348120
[strallc:2395091] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3863a42520]
[strallc:2395091] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3855348120]
[strallc:2395091] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f38552c8c1a]
[strallc:2395091] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f38553683e3]
[strallc:2395091] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3855064a13]
[strallc:2395091] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3855120ce5]
[strallc:2395091] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f38556b52c3]
[strallc:2395091] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f38556be7f9]
[strallc:2395091] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f385565f628]
[strallc:2395091] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3855662c2d]
[strallc:2395091] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3855662ea9]
[strallc:2395091] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3863c92d23]
[strallc:2395091] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f38645c948f]
[strallc:2395091] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f38645d8d75]
[strallc:2395091] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3864e47da5]
[strallc:2395091] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3864e48285]
[strallc:2395091] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x562cb6063ca8]
[strallc:2395091] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f38647e01cb]
[strallc:2395091] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f38647e6183]
[strallc:2395091] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f38647e8093]
[strallc:2395091] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f38647e8c57]
[strallc:2395091] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BLASUnitTests(main+0x4f)[0x562cb60619af]
[strallc:2395091] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3863a29d90]
[strallc:2395091] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3863a29e40]
[strallc:2395091] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BLASUnitTests(_start+0x25)[0x562cb6061aa5]
[strallc:2395091] *** End of error message ***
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
"runBLASUnitTests" end time: Oct 31 05:51 MDT
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runElectroThermalUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.76e-06)

Running unit tests ...

[strallc:2395098] *** Process received signal ***
[strallc:2395098] Signal: Floating point exception (8)
[strallc:2395098] Signal code: Invalid floating point operation (7)
[strallc:2395098] Failing at address: 0x7f2c74548120
[strallc:2395098] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2c79842520]
[strallc:2395098] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2c74548120]
[strallc:2395098] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2c744c8c1a]
[strallc:2395098] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2c745683e3]
[strallc:2395098] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2c74264a13]
[strallc:2395098] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2c74320ce5]
[strallc:2395098] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2c748f02c3]
[strallc:2395098] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2c748f97f9]
[strallc:2395098] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2c7489a628]
[strallc:2395098] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2c7489dc2d]
[strallc:2395098] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2c7489dea9]
[strallc:2395098] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2c79f89d23]
[strallc:2395098] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2c7a90148f]
[strallc:2395098] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2c7a910d75]
[strallc:2395098] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2c83245da5]
[strallc:2395098] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2c83246285]
[strallc:2395098] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55d9e425d712]
[strallc:2395098] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2c830eb1cb]
[strallc:2395098] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2c830f1183]
[strallc:2395098] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2c830f3093]
[strallc:2395098] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2c830f3c57]
[strallc:2395098] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55d9e425b44f]
[strallc:2395098] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2c79829d90]
[strallc:2395098] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2c79829e40]
[strallc:2395098] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55d9e425b545]
[strallc:2395098] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Oct 31 05:51 MDT
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runEllipticNitscheUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.51e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.00037 sec)
[strallc:2395105] *** Process received signal ***
[strallc:2395105] Signal: Floating point exception (8)
[strallc:2395105] Signal code: Invalid floating point operation (7)
[strallc:2395105] Failing at address: 0x7fad42748120
[strallc:2395105] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fad47a42520]
[strallc:2395105] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fad42748120]
[strallc:2395105] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fad426c8c1a]
[strallc:2395105] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fad427683e3]
[strallc:2395105] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fad42464a13]
[strallc:2395105] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fad42520ce5]
[strallc:2395105] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fad42af02c3]
[strallc:2395105] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fad42af97f9]
[strallc:2395105] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fad42a9a628]
[strallc:2395105] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fad42a9dc2d]
[strallc:2395105] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fad42a9dea9]
[strallc:2395105] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fad48b34d23]
[strallc:2395105] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fad48ba948f]
[strallc:2395105] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fad48bb8d75]
[strallc:2395105] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fad514fbda5]
[strallc:2395105] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fad514fc285]
[strallc:2395105] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55b23cbfed6e]
[strallc:2395105] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fad48cb91cb]
[strallc:2395105] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fad48cbf183]
[strallc:2395105] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fad48cc1093]
[strallc:2395105] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fad48cc1c57]
[strallc:2395105] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55b23cbfa8df]
[strallc:2395105] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fad47a29d90]
[strallc:2395105] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fad47a29e40]
[strallc:2395105] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55b23cbfa9d5]
[strallc:2395105] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Oct 31 05:51 MDT
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runLinearMaterialModelUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.09e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000181 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000118 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (3.32e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.27e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.29e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.07e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.03e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.14e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.49e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.53e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (7.2e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000201 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.47e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.56e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.92e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.88e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.4e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.9e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.37e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.24e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (6.17e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.05e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.1e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.06e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)

Total Time: 0.00244 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Oct 31 05:51 MDT
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runPlatoMaterialModelUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.01e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00038 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (3.86e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000374 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00299 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000314 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00296 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000301 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000717 sec)

Total Time: 0.00837 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Oct 31 05:51 MDT
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runMaterialBasisUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000465 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000157 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000141 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000155 sec)

Total Time: 0.00107 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Oct 31 05:51 MDT
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runReadDataUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.36e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.07e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.2e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.33e-05 sec)
[strallc:2395133] *** Process received signal ***
[strallc:2395133] Signal: Floating point exception (8)
[strallc:2395133] Signal code: Invalid floating point operation (7)
[strallc:2395133] Failing at address: 0x7fbf1e748120
[strallc:2395133] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbf23c42520]
[strallc:2395133] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbf1e748120]
[strallc:2395133] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbf1e6c8c1a]
[strallc:2395133] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbf1e7683e3]
[strallc:2395133] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbf1e464a13]
[strallc:2395133] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbf1e520ce5]
[strallc:2395133] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbf1eaf02c3]
[strallc:2395133] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbf1eaf97f9]
[strallc:2395133] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbf1ea9a628]
[strallc:2395133] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbf1ea9dc2d]
[strallc:2395133] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbf1ea9dea9]
[strallc:2395133] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbf242afd23]
[strallc:2395133] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbf24d3948f]
[strallc:2395133] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbf24d48d75]
[strallc:2395133] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbf2d4b2da5]
[strallc:2395133] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbf2d4b3285]
[strallc:2395133] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5639c42d7927]
[strallc:2395133] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbf24de01cb]
[strallc:2395133] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbf24de6183]
[strallc:2395133] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbf24de8093]
[strallc:2395133] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbf24de8c57]
[strallc:2395133] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ReadDataUnitTests(main+0x4f)[0x5639c42d357f]
[strallc:2395133] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbf23c29d90]
[strallc:2395133] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbf23c29e40]
[strallc:2395133] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ReadDataUnitTests(_start+0x25)[0x5639c42d3675]
[strallc:2395133] *** End of error message ***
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
"runReadDataUnitTests" end time: Oct 31 05:51 MDT
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runPlatoSpatialModelUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-06)

Running unit tests ...

[strallc:2395140] *** Process received signal ***
[strallc:2395140] Signal: Floating point exception (8)
[strallc:2395140] Signal code: Invalid floating point operation (7)
[strallc:2395140] Failing at address: 0x7f4cc4b48120
[strallc:2395140] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4cc9e42520]
[strallc:2395140] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4cc4b48120]
[strallc:2395140] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4cc4ac8c1a]
[strallc:2395140] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4cc4b683e3]
[strallc:2395140] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4cc4864a13]
[strallc:2395140] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4cc4920ce5]
[strallc:2395140] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4cc4ef02c3]
[strallc:2395140] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4cc4ef97f9]
[strallc:2395140] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4cc4e9a628]
[strallc:2395140] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4cc4e9dc2d]
[strallc:2395140] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4cc4e9dea9]
[strallc:2395140] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4cca996d23]
[strallc:2395140] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4cd38b548f]
[strallc:2395140] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4cd38c4d75]
[strallc:2395140] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4cd3995da5]
[strallc:2395140] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4cd3996285]
[strallc:2395140] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55f4bdcc4b82]
[strallc:2395140] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4cd39621cb]
[strallc:2395140] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4cd3968183]
[strallc:2395140] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4cd396a093]
[strallc:2395140] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4cd396ac57]
[strallc:2395140] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55f4bdcc23df]
[strallc:2395140] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4cc9e29d90]
[strallc:2395140] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4cc9e29e40]
[strallc:2395140] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55f4bdcc24d5]
[strallc:2395140] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Oct 31 05:51 MDT
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runElementUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.36e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.82e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.92e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.29e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.03e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.28e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.73e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.57e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9.84e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.16e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.43e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.74e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.24e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.1e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000186 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000183 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.54e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.08e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.93e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.74e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.08e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000134 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.56e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.31e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.84e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.42e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (1.84e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.35e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.67e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.12e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.52e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.17e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.42e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.98e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.32e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.59e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.09e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (2.89e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.36e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.99e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.48e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.55e-05 sec)
[strallc:2395147] *** Process received signal ***
[strallc:2395147] Signal: Floating point exception (8)
[strallc:2395147] Signal code: Invalid floating point operation (7)
[strallc:2395147] Failing at address: 0x7f773c748120
[strallc:2395147] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f774aa42520]
[strallc:2395147] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f773c748120]
[strallc:2395147] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f773c6c8c1a]
[strallc:2395147] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f773c7683e3]
[strallc:2395147] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f773c464a13]
[strallc:2395147] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f773c520ce5]
[strallc:2395147] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f773cab52c3]
[strallc:2395147] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f773cabe7f9]
[strallc:2395147] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f773ca5f628]
[strallc:2395147] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f773ca62c2d]
[strallc:2395147] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f773ca62ea9]
[strallc:2395147] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f774b04ed23]
[strallc:2395147] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f774b56048f]
[strallc:2395147] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f774b56fd75]
[strallc:2395147] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f774b80dda5]
[strallc:2395147] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f774b80e285]
[strallc:2395147] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fbd4e849a8]
[strallc:2395147] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f774b6b51cb]
[strallc:2395147] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f774b6bb183]
[strallc:2395147] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f774b6bd093]
[strallc:2395147] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f774b6bdc57]
[strallc:2395147] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElementUnitTests(main+0x4f)[0x55fbd4e5ae9f]
[strallc:2395147] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f774aa29d90]
[strallc:2395147] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f774aa29e40]
[strallc:2395147] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElementUnitTests(_start+0x25)[0x55fbd4e5af95]
[strallc:2395147] *** End of error message ***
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
"runElementUnitTests" end time: Oct 31 05:51 MDT
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runPlatoMathTypesUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.29e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000629 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000137 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (5.35e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.36e-05 sec)

Total Time: 0.000968 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Oct 31 05:51 MDT
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runTensorNormUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.81e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000191 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (5.13e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (3.71e-05 sec)

Total Time: 0.000355 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Oct 31 05:51 MDT
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.33e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (7.08e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (3.07e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.77e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.75e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.1e-05 sec)

Total Time: 0.000167 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Oct 31 05:51 MDT
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runThermostaticUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.64e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000221 sec)
[strallc:2395175] *** Process received signal ***
[strallc:2395175] Signal: Floating point exception (8)
[strallc:2395175] Signal code: Invalid floating point operation (7)
[strallc:2395175] Failing at address: 0x7f22d3748120
[strallc:2395175] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f22d8a42520]
[strallc:2395175] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f22d3748120]
[strallc:2395175] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f22d36c8c1a]
[strallc:2395175] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f22d37683e3]
[strallc:2395175] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f22d3464a13]
[strallc:2395175] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f22d3520ce5]
[strallc:2395175] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f22d3af02c3]
[strallc:2395175] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f22d3af97f9]
[strallc:2395175] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f22d3a9a628]
[strallc:2395175] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f22d3a9dc2d]
[strallc:2395175] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f22d3a9dea9]
[strallc:2395175] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f22d90afd23]
[strallc:2395175] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f22d9b5848f]
[strallc:2395175] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f22d9b67d75]
[strallc:2395175] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f22e23eeda5]
[strallc:2395175] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f22e23ef285]
[strallc:2395175] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e84b4a2c78]
[strallc:2395175] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f22d9be01cb]
[strallc:2395175] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f22d9be6183]
[strallc:2395175] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f22d9be8093]
[strallc:2395175] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f22d9be8c57]
[strallc:2395175] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55e84b4921ef]
[strallc:2395175] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f22d8a29d90]
[strallc:2395175] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f22d8a29e40]
[strallc:2395175] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55e84b4922e5]
[strallc:2395175] *** End of error message ***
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
"runThermostaticUnitTests" end time: Oct 31 05:51 MDT
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runElastostaticUnitTests" start time: Oct 31 05:51 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

[strallc:2395182] *** Process received signal ***
[strallc:2395182] Signal: Floating point exception (8)
[strallc:2395182] Signal code: Invalid floating point operation (7)
[strallc:2395182] Failing at address: 0x7fa056748120
[strallc:2395182] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa05ba42520]
[strallc:2395182] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa056748120]
[strallc:2395182] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa0566c8c1a]
[strallc:2395182] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa0567683e3]
[strallc:2395182] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa056464a13]
[strallc:2395182] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa056520ce5]
[strallc:2395182] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa056af02c3]
[strallc:2395182] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa056af97f9]
[strallc:2395182] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa056a9a628]
[strallc:2395182] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa056a9dc2d]
[strallc:2395182] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa056a9dea9]
[strallc:2395182] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa05c0afd23]
[strallc:2395182] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa05cb5848f]
[strallc:2395182] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa05cb67d75]
[strallc:2395182] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa065403da5]
[strallc:2395182] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa065404285]
[strallc:2395182] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56072f4e0323]
[strallc:2395182] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa05cbe01cb]
[strallc:2395182] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa05cbe6183]
[strallc:2395182] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa05cbe8093]
[strallc:2395182] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa05cbe8c57]
[strallc:2395182] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56072f4d011f]
[strallc:2395182] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa05ba29d90]
[strallc:2395182] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa05ba29e40]
[strallc:2395182] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticUnitTests(_start+0x25)[0x56072f4d0215]
[strallc:2395182] *** End of error message ***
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
"runElastostaticUnitTests" end time: Oct 31 05:52 MDT
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runElastic_Tet10UnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.78e-06)

Running unit tests ...

[strallc:2395189] *** Process received signal ***
[strallc:2395189] Signal: Floating point exception (8)
[strallc:2395189] Signal code: Invalid floating point operation (7)
[strallc:2395189] Failing at address: 0x7ff81ed48120
[strallc:2395189] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff824042520]
[strallc:2395189] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff81ed48120]
[strallc:2395189] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff81ecc8c1a]
[strallc:2395189] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff81ed683e3]
[strallc:2395189] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff81ea64a13]
[strallc:2395189] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff81eb20ce5]
[strallc:2395189] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff81f0f02c3]
[strallc:2395189] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff81f0f97f9]
[strallc:2395189] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff81f09a628]
[strallc:2395189] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff81f09dc2d]
[strallc:2395189] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff81f09dea9]
[strallc:2395189] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff824b96d23]
[strallc:2395189] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff82dab748f]
[strallc:2395189] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff82dac6d75]
[strallc:2395189] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff82db97da5]
[strallc:2395189] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff82db98285]
[strallc:2395189] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55cb7e7cb273]
[strallc:2395189] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff82db641cb]
[strallc:2395189] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff82db6a183]
[strallc:2395189] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff82db6c093]
[strallc:2395189] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff82db6cc57]
[strallc:2395189] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55cb7e7b695f]
[strallc:2395189] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff824029d90]
[strallc:2395189] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff824029e40]
[strallc:2395189] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55cb7e7b6a55]
[strallc:2395189] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Oct 31 05:52 MDT
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runThermoelasticUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[strallc:2395196] *** Process received signal ***
[strallc:2395196] Signal: Floating point exception (8)
[strallc:2395196] Signal code: Invalid floating point operation (7)
[strallc:2395196] Failing at address: 0x7f747ab48120
[strallc:2395196] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f747fe42520]
[strallc:2395196] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f747ab48120]
[strallc:2395196] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f747aac8c1a]
[strallc:2395196] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f747ab683e3]
[strallc:2395196] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f747a864a13]
[strallc:2395196] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f747a920ce5]
[strallc:2395196] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f747aef02c3]
[strallc:2395196] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f747aef97f9]
[strallc:2395196] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f747ae9a628]
[strallc:2395196] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f747ae9dc2d]
[strallc:2395196] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f747ae9dea9]
[strallc:2395196] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7480596d23]
[strallc:2395196] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7480f8948f]
[strallc:2395196] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7480f98d75]
[strallc:2395196] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f74898c2540]
[strallc:2395196] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x56145584ac89]
[strallc:2395196] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f74810b91cb]
[strallc:2395196] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f74810bf183]
[strallc:2395196] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f74810c1093]
[strallc:2395196] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f74810c1c57]
[strallc:2395196] [20] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x56145584790f]
[strallc:2395196] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f747fe29d90]
[strallc:2395196] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f747fe29e40]
[strallc:2395196] [23] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x561455847a05]
[strallc:2395196] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Oct 31 05:52 MDT
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runAugLagStressUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.64e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (5.7e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.06e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.28e-05 sec)
[strallc:2395203] *** Process received signal ***
[strallc:2395203] Signal: Floating point exception (8)
[strallc:2395203] Signal code: Invalid floating point operation (7)
[strallc:2395203] Failing at address: 0x7f069b748120
[strallc:2395203] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f06a0a42520]
[strallc:2395203] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f069b748120]
[strallc:2395203] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f069b6c8c1a]
[strallc:2395203] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f069b7683e3]
[strallc:2395203] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f069b464a13]
[strallc:2395203] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f069b520ce5]
[strallc:2395203] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f069baf02c3]
[strallc:2395203] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f069baf97f9]
[strallc:2395203] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f069ba9a628]
[strallc:2395203] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f069ba9dc2d]
[strallc:2395203] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f069ba9dea9]
[strallc:2395203] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f06a223bd23]
[strallc:2395203] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f06a22b048f]
[strallc:2395203] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f06a22bfd75]
[strallc:2395203] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f06aabfbda5]
[strallc:2395203] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f06aabfc285]
[strallc:2395203] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x556a11166138]
[strallc:2395203] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f06a23e01cb]
[strallc:2395203] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f06a23e6183]
[strallc:2395203] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f06a23e8093]
[strallc:2395203] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f06a23e8c57]
[strallc:2395203] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressUnitTests(main+0x4f)[0x556a1115c79f]
[strallc:2395203] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f06a0a29d90]
[strallc:2395203] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f06a0a29e40]
[strallc:2395203] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressUnitTests(_start+0x25)[0x556a1115c895]
[strallc:2395203] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Oct 31 05:52 MDT
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runElectrostaticsUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.07e-06)

Running unit tests ...

[strallc:2395210] *** Process received signal ***
[strallc:2395210] Signal: Floating point exception (8)
[strallc:2395210] Signal code: Invalid floating point operation (7)
[strallc:2395210] Failing at address: 0x7f7481b48120
[strallc:2395210] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7486e42520]
[strallc:2395210] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7481b48120]
[strallc:2395210] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7481ac8c1a]
[strallc:2395210] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7481b683e3]
[strallc:2395210] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7481864a13]
[strallc:2395210] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7481920ce5]
[strallc:2395210] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7481ef02c3]
[strallc:2395210] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7481ef97f9]
[strallc:2395210] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7481e9a628]
[strallc:2395210] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7481e9dc2d]
[strallc:2395210] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7481e9dea9]
[strallc:2395210] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7487996d23]
[strallc:2395210] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7487f1248f]
[strallc:2395210] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7487f21d75]
[strallc:2395210] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7490934da5]
[strallc:2395210] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7490935285]
[strallc:2395210] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56448d9ba748]
[strallc:2395210] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f74909011cb]
[strallc:2395210] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7490907183]
[strallc:2395210] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7490909093]
[strallc:2395210] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7490909c57]
[strallc:2395210] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56448d9b590f]
[strallc:2395210] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7486e29d90]
[strallc:2395210] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7486e29e40]
[strallc:2395210] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56448d9b5a05]
[strallc:2395210] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Oct 31 05:52 MDT
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runElectroelasticUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.34e-06)

Running unit tests ...

[strallc:2395217] *** Process received signal ***
[strallc:2395217] Signal: Floating point exception (8)
[strallc:2395217] Signal code: Invalid floating point operation (7)
[strallc:2395217] Failing at address: 0x7fd6b2548120
[strallc:2395217] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd6b7842520]
[strallc:2395217] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd6b2548120]
[strallc:2395217] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd6b24c8c1a]
[strallc:2395217] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd6b25683e3]
[strallc:2395217] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd6b2264a13]
[strallc:2395217] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd6b2320ce5]
[strallc:2395217] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd6b28f02c3]
[strallc:2395217] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd6b28f97f9]
[strallc:2395217] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd6b289a628]
[strallc:2395217] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd6b289dc2d]
[strallc:2395217] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd6b289dea9]
[strallc:2395217] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd6b8914d23]
[strallc:2395217] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd6b898948f]
[strallc:2395217] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd6b8998d75]
[strallc:2395217] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd6c12dada5]
[strallc:2395217] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd6c12db285]
[strallc:2395217] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55657391ded3]
[strallc:2395217] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd6b8ab91cb]
[strallc:2395217] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd6b8abf183]
[strallc:2395217] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd6b8ac1093]
[strallc:2395217] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd6b8ac1c57]
[strallc:2395217] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55657391bf5f]
[strallc:2395217] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd6b7829d90]
[strallc:2395217] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd6b7829e40]
[strallc:2395217] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55657391c055]
[strallc:2395217] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Oct 31 05:52 MDT
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runSolutionFunctionUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.48e-06)

Running unit tests ...

[strallc:2395224] *** Process received signal ***
[strallc:2395224] Signal: Floating point exception (8)
[strallc:2395224] Signal code: Invalid floating point operation (7)
[strallc:2395224] Failing at address: 0x7f61aa148120
[strallc:2395224] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f61af442520]
[strallc:2395224] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f61aa148120]
[strallc:2395224] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f61aa0c8c1a]
[strallc:2395224] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f61aa1683e3]
[strallc:2395224] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f61a9e64a13]
[strallc:2395224] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f61a9f20ce5]
[strallc:2395224] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f61aa4f02c3]
[strallc:2395224] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f61aa4f97f9]
[strallc:2395224] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f61aa49a628]
[strallc:2395224] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f61aa49dc2d]
[strallc:2395224] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f61aa49dea9]
[strallc:2395224] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f61afb96d23]
[strallc:2395224] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f61b056a48f]
[strallc:2395224] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f61b0579d75]
[strallc:2395224] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f61b8ea8540]
[strallc:2395224] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x563f7fd5a562]
[strallc:2395224] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f61b06b91cb]
[strallc:2395224] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f61b06bf183]
[strallc:2395224] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f61b06c1093]
[strallc:2395224] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f61b06c1c57]
[strallc:2395224] [20] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x563f7fd5884f]
[strallc:2395224] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f61af429d90]
[strallc:2395224] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f61af429e40]
[strallc:2395224] [23] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x563f7fd58945]
[strallc:2395224] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Oct 31 05:52 MDT
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runSolverInterfaceUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.26e-06)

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
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000009 s

TachoSolver: Release
====================
[Passed] (0.000665 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000206 sec)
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
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000006 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.000183 sec)
[strallc:2395231] *** Process received signal ***
[strallc:2395231] Signal: Floating point exception (8)
[strallc:2395231] Signal code: Invalid floating point operation (7)
[strallc:2395231] Failing at address: 0x7f4d20b48120
[strallc:2395231] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4d25a42520]
[strallc:2395231] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4d20b48120]
[strallc:2395231] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4d20ac8c1a]
[strallc:2395231] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4d20b683e3]
[strallc:2395231] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4d20864a13]
[strallc:2395231] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4d20920ce5]
[strallc:2395231] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4d20ef02c3]
[strallc:2395231] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4d20ef97f9]
[strallc:2395231] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4d20e9a628]
[strallc:2395231] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4d20e9dc2d]
[strallc:2395231] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4d20e9dea9]
[strallc:2395231] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4d260afd23]
[strallc:2395231] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4d2654048f]
[strallc:2395231] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4d2654fd75]
[strallc:2395231] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4d30002da5]
[strallc:2395231] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4d30003285]
[strallc:2395231] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x560009af0b56]
[strallc:2395231] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4d26b511cb]
[strallc:2395231] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4d26b57183]
[strallc:2395231] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4d26b59093]
[strallc:2395231] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4d26b59c57]
[strallc:2395231] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x560009ae2fff]
[strallc:2395231] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4d25a29d90]
[strallc:2395231] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4d25a29e40]
[strallc:2395231] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x560009ae30f5]
[strallc:2395231] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Oct 31 05:52 MDT
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runAugLagStressCriterionUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.57e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000257 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (7.61e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000128 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (5.62e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.18e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.81e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.69e-05 sec)
[strallc:2395238] *** Process received signal ***
[strallc:2395238] Signal: Floating point exception (8)
[strallc:2395238] Signal code: Invalid floating point operation (7)
[strallc:2395238] Failing at address: 0x7fd96bb48120
[strallc:2395238] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd970e42520]
[strallc:2395238] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd96bb48120]
[strallc:2395238] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd96bac8c1a]
[strallc:2395238] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd96bb683e3]
[strallc:2395238] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd96b864a13]
[strallc:2395238] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd96b920ce5]
[strallc:2395238] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd96bef02c3]
[strallc:2395238] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd96bef97f9]
[strallc:2395238] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd96be9a628]
[strallc:2395238] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd96be9dc2d]
[strallc:2395238] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd96be9dea9]
[strallc:2395238] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd971996d23]
[strallc:2395238] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd97269148f]
[strallc:2395238] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd9726a0d75]
[strallc:2395238] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd97afcbda5]
[strallc:2395238] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd97afcc285]
[strallc:2395238] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56049c77aca8]
[strallc:2395238] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd9727e01cb]
[strallc:2395238] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd9727e6183]
[strallc:2395238] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd9727e8093]
[strallc:2395238] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd9727e8c57]
[strallc:2395238] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x56049c771e1f]
[strallc:2395238] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd970e29d90]
[strallc:2395238] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd970e29e40]
[strallc:2395238] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x56049c771f15]
[strallc:2395238] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Oct 31 05:52 MDT
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runMultipointConstraintUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

[strallc:2395245] *** Process received signal ***
[strallc:2395245] Signal: Floating point exception (8)
[strallc:2395245] Signal code: Invalid floating point operation (7)
[strallc:2395245] Failing at address: 0x7f4e40748120
[strallc:2395245] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4e45a42520]
[strallc:2395245] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4e40748120]
[strallc:2395245] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4e406c8c1a]
[strallc:2395245] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4e407683e3]
[strallc:2395245] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4e40464a13]
[strallc:2395245] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4e40520ce5]
[strallc:2395245] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4e40af02c3]
[strallc:2395245] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4e40af97f9]
[strallc:2395245] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4e40a9a628]
[strallc:2395245] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4e40a9dc2d]
[strallc:2395245] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4e40a9dea9]
[strallc:2395245] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4e46596d23]
[strallc:2395245] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4e4729148f]
[strallc:2395245] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4e472a0d75]
[strallc:2395245] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4e4fc64da5]
[strallc:2395245] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4e4fc65285]
[strallc:2395245] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55db2274380f]
[strallc:2395245] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4e473e01cb]
[strallc:2395245] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4e473e6183]
[strallc:2395245] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4e473e8093]
[strallc:2395245] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4e473e8c57]
[strallc:2395245] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55db2273fd5f]
[strallc:2395245] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4e45a29d90]
[strallc:2395245] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4e45a29e40]
[strallc:2395245] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55db2273fe55]
[strallc:2395245] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Oct 31 05:52 MDT
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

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
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 2.012121e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00955 sec)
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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.0048 sec)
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
             time for numeric factorization:                    0.000137 s
             total time spent:                                  0.000154 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.576628e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000132 s
             total time spent:                                  0.000148 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000129 s
             total time spent:                                  0.000145 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.569136e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000130 s
             total time spent:                                  0.000145 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.400581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000130 s
             total time spent:                                  0.000145 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.694600e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000129 s
             total time spent:                                  0.000143 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.237166e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000086 s
             total time spent:                                  0.000097 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.722538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000095 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.495105e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000095 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.362815e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000094 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 2.050039e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000096 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.570089e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000095 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.388810e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000095 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.187868e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000084 s
             total time spent:                                  0.000094 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.826046e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000095 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.113703e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000085 s
             total time spent:                                  0.000095 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.769106e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000084 s
             total time spent:                                  0.000095 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.659939e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000064 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.185438e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.564168e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.697381e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.234850e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.653340e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.697644e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.420276e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.823684e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.595816e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.71791486e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     6.51922960e-13
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.03028697e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     5.76712011e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     5.04842390e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     3.40314443e-09
TachoSolver: Release
====================
[Passed] (0.039 sec)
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
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 2.012121e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00478 sec)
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
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000028 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.00398 sec)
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
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.977042e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.160929e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.265998e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 2.204685e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.209610e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.493225e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.692602e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.727943e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 2.140070e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.759422e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.562929e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.801805e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.627816e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.314602e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.635489e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.159910e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.493813e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.720080e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.005061e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.466948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.492774e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.675023e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.361806e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.085003e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644944e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     8.50874926e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     1.40643053e-12
1.00000000e-03     2.24863477e+00     2.24863477e+00     1.70676806e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     2.73218781e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     1.48685464e-09
1.00000000e-06     2.24863477e+00     2.24863479e+00     2.09527653e-08
TachoSolver: Release
====================
[Passed] (0.0189 sec)

Total Time: 0.0812 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.33 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Oct 31 05:52 MDT
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.76e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.25e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.54e-05 sec)
[strallc:2395259] *** Process received signal ***
[strallc:2395259] Signal: Floating point exception (8)
[strallc:2395259] Signal code: Invalid floating point operation (7)
[strallc:2395259] Failing at address: 0x7fe6d9548120
[strallc:2395259] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe6de842520]
[strallc:2395259] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe6d9548120]
[strallc:2395259] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe6d94c8c1a]
[strallc:2395259] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe6d95683e3]
[strallc:2395259] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe6d9264a13]
[strallc:2395259] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe6d9320ce5]
[strallc:2395259] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe6d98f02c3]
[strallc:2395259] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe6d98f97f9]
[strallc:2395259] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe6d989a628]
[strallc:2395259] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe6d989dc2d]
[strallc:2395259] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe6d989dea9]
[strallc:2395259] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe6def96d23]
[strallc:2395259] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe6df94048f]
[strallc:2395259] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe6df94fd75]
[strallc:2395259] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe6e828eda5]
[strallc:2395259] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe6e828f285]
[strallc:2395259] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x560d793bb74b]
[strallc:2395259] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe6e81341cb]
[strallc:2395259] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe6e813a183]
[strallc:2395259] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe6e813c093]
[strallc:2395259] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe6e813cc57]
[strallc:2395259] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x560d793ab29f]
[strallc:2395259] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe6de829d90]
[strallc:2395259] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe6de829e40]
[strallc:2395259] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x560d793ab395]
[strallc:2395259] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Oct 31 05:52 MDT
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.84e-06)

Running unit tests ...

[strallc:2395266] *** Process received signal ***
[strallc:2395266] Signal: Floating point exception (8)
[strallc:2395266] Signal code: Invalid floating point operation (7)
[strallc:2395266] Failing at address: 0x7fa699548120
[strallc:2395266] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa69e842520]
[strallc:2395266] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa699548120]
[strallc:2395266] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa6994c8c1a]
[strallc:2395266] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa6995683e3]
[strallc:2395266] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa699264a13]
[strallc:2395266] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa699320ce5]
[strallc:2395266] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa6998f02c3]
[strallc:2395266] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa6998f97f9]
[strallc:2395266] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa69989a628]
[strallc:2395266] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa69989dc2d]
[strallc:2395266] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa69989dea9]
[strallc:2395266] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa69f396d23]
[strallc:2395266] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa69f93248f]
[strallc:2395266] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa69f941d75]
[strallc:2395266] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa6a835dda5]
[strallc:2395266] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa6a835e285]
[strallc:2395266] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561dd2725888]
[strallc:2395266] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa6a832a1cb]
[strallc:2395266] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa6a8330183]
[strallc:2395266] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa6a8332093]
[strallc:2395266] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa6a8332c57]
[strallc:2395266] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x561dd2707aef]
[strallc:2395266] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa69e829d90]
[strallc:2395266] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa69e829e40]
[strallc:2395266] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x561dd2707be5]
[strallc:2395266] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Oct 31 05:52 MDT
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runHelmholtzFilterUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.63e-06)

Running unit tests ...

[strallc:2395273] *** Process received signal ***
[strallc:2395273] Signal: Floating point exception (8)
[strallc:2395273] Signal code: Invalid floating point operation (7)
[strallc:2395273] Failing at address: 0x7f5699b48120
[strallc:2395273] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f569ee42520]
[strallc:2395273] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5699b48120]
[strallc:2395273] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5699ac8c1a]
[strallc:2395273] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5699b683e3]
[strallc:2395273] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5699864a13]
[strallc:2395273] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-uixegmznqpxcpcjygliojnflsxcdvugg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5699920ce5]
[strallc:2395273] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5699ef02c3]
[strallc:2395273] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5699ef97f9]
[strallc:2395273] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5699e9a628]
[strallc:2395273] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5699e9dc2d]
[strallc:2395273] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ucvgz3rc7tkhvavrtndocoithjdscvo2/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5699e9dea9]
[strallc:2395273] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f569f596d23]
[strallc:2395273] [12] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f56a065148f]
[strallc:2395273] [13] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f56a0660d75]
[strallc:2395273] [14] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f56a8f02da5]
[strallc:2395273] [15] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f56a8f03285]
[strallc:2395273] [16] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x564d9c5f3033]
[strallc:2395273] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f56a06b91cb]
[strallc:2395273] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f56a06bf183]
[strallc:2395273] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f56a06c1093]
[strallc:2395273] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-23sbzrrw5qkm5v66neg23rfbrmodfgn6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f56a06c1c57]
[strallc:2395273] [21] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x564d9c5eabef]
[strallc:2395273] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f569ee29d90]
[strallc:2395273] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f569ee29e40]
[strallc:2395273] [24] /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x564d9c5eace5]
[strallc:2395273] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Oct 31 05:52 MDT
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runTachoSolverUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.31e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.2015e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 9.636e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000024 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000090 s

ExternalInterface:: factorize time 0.000109101
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000011 s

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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.00022185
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
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000203843
tacho:: relative error = 4.67673e-16
tacho PASS 
TachoSolver: Release
====================
testing double type (non-symmetric matrix)--------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 1.3913e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.781e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000067 s

ExternalInterface:: factorize time 8.6004e-05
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

tacho:: solve time (10) = 0.000203403
tacho:: relative error = 1.59389e-16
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

tacho:: solve time (10) = 0.000199772
tacho:: relative error = 2.1883e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00131 sec)

Total Time: 0.0014 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Oct 31 05:52 MDT
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-3cdifdwqhz6hefjy4fswuxsrb254xfvh/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests
"runMeshMapUnitTests" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.33e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0146 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0067 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00302 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00528 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.68e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.93e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00346 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00346 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00323 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00123 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.0037 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00345 sec)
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
 [FAILED]  (0.00128 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00379 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.08 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.37 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[62905,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.63 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Oct 31 05:52 MDT
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-yhtl2bp/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Oct 31 05:52 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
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
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (9.9e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.8e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.1e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.8e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.7e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.6e-05 sec)

Total Time: 0.000539 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Oct 31 05:52 MDT
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Oct 31 05:52 MDT
