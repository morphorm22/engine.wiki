Start testing: Nov 14 03:52 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.49e-06)

Running unit tests ...

[strallc:1631285] *** Process received signal ***
[strallc:1631285] Signal: Floating point exception (8)
[strallc:1631285] Signal code: Invalid floating point operation (7)
[strallc:1631285] Failing at address: 0x7fabdcf48120
[strallc:1631285] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fabe2242520]
[strallc:1631285] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fabdcf48120]
[strallc:1631285] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fabdcec8c1a]
[strallc:1631285] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fabdcf683e3]
[strallc:1631285] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fabdcc64a13]
[strallc:1631285] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fabdcd20ce5]
[strallc:1631285] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fabdd2f02c3]
[strallc:1631285] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fabdd2f97f9]
[strallc:1631285] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fabdd29a628]
[strallc:1631285] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fabdd29dc2d]
[strallc:1631285] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7fabdd29dea9]
[strallc:1631285] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7fabe2d96d23]
[strallc:1631285] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fabebccb48f]
[strallc:1631285] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fabebcdad75]
[strallc:1631285] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fabebdabda5]
[strallc:1631285] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fabebdac285]
[strallc:1631285] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55614b523796]
[strallc:1631285] [17] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55614b5251ad]
[strallc:1631285] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fabebd781cb]
[strallc:1631285] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fabebd7e183]
[strallc:1631285] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fabebd80093]
[strallc:1631285] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fabebd80c57]
[strallc:1631285] [22] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55614b4fbb7f]
[strallc:1631285] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fabe2229d90]
[strallc:1631285] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fabe2229e40]
[strallc:1631285] [25] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55614b4fbc75]
[strallc:1631285] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 14 03:52 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runBLASUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.62e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (7.81e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.77e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000135 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.06e-06 sec)
[strallc:1631292] *** Process received signal ***
[strallc:1631292] Signal: Floating point exception (8)
[strallc:1631292] Signal code: Invalid floating point operation (7)
[strallc:1631292] Failing at address: 0x7f812a948120
[strallc:1631292] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f813a042520]
[strallc:1631292] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f812a948120]
[strallc:1631292] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f812a8c8c1a]
[strallc:1631292] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f812a9683e3]
[strallc:1631292] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f812a664a13]
[strallc:1631292] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f812a720ce5]
[strallc:1631292] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f812acf02c3]
[strallc:1631292] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f812acf97f9]
[strallc:1631292] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f812ac9a628]
[strallc:1631292] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f812ac9dc2d]
[strallc:1631292] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f812ac9dea9]
[strallc:1631292] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f813a285d23]
[strallc:1631292] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f813a7c848f]
[strallc:1631292] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f813a7d7d75]
[strallc:1631292] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f813b375da5]
[strallc:1631292] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f813b376285]
[strallc:1631292] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x557f1bc6fca8]
[strallc:1631292] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f813b3421cb]
[strallc:1631292] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f813b348183]
[strallc:1631292] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f813b34a093]
[strallc:1631292] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f813b34ac57]
[strallc:1631292] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BLASUnitTests(main+0x4f)[0x557f1bc6d9af]
[strallc:1631292] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f813a029d90]
[strallc:1631292] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f813a029e40]
[strallc:1631292] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BLASUnitTests(_start+0x25)[0x557f1bc6daa5]
[strallc:1631292] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 14 03:52 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runElectroThermalUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.92e-06)

Running unit tests ...

[strallc:1631299] *** Process received signal ***
[strallc:1631299] Signal: Floating point exception (8)
[strallc:1631299] Signal code: Invalid floating point operation (7)
[strallc:1631299] Failing at address: 0x7f839fd48120
[strallc:1631299] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f83a5042520]
[strallc:1631299] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f839fd48120]
[strallc:1631299] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f839fcc8c1a]
[strallc:1631299] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f839fd683e3]
[strallc:1631299] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f839fa64a13]
[strallc:1631299] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f839fb20ce5]
[strallc:1631299] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f83a00f02c3]
[strallc:1631299] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f83a00f97f9]
[strallc:1631299] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f83a009a628]
[strallc:1631299] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f83a009dc2d]
[strallc:1631299] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f83a009dea9]
[strallc:1631299] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f83a56afd23]
[strallc:1631299] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f83a615248f]
[strallc:1631299] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f83a6161d75]
[strallc:1631299] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f83ae9e3da5]
[strallc:1631299] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f83ae9e4285]
[strallc:1631299] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x563fd55cf712]
[strallc:1631299] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f83a61e01cb]
[strallc:1631299] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f83a61e6183]
[strallc:1631299] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f83a61e8093]
[strallc:1631299] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f83a61e8c57]
[strallc:1631299] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x563fd55cd44f]
[strallc:1631299] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f83a5029d90]
[strallc:1631299] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f83a5029e40]
[strallc:1631299] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x563fd55cd545]
[strallc:1631299] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 14 03:52 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.52e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000318 sec)
[strallc:1631306] *** Process received signal ***
[strallc:1631306] Signal: Floating point exception (8)
[strallc:1631306] Signal code: Invalid floating point operation (7)
[strallc:1631306] Failing at address: 0x7f4da3b48120
[strallc:1631306] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4da8e42520]
[strallc:1631306] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4da3b48120]
[strallc:1631306] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4da3ac8c1a]
[strallc:1631306] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4da3b683e3]
[strallc:1631306] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4da3864a13]
[strallc:1631306] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4da3920ce5]
[strallc:1631306] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4da3ef02c3]
[strallc:1631306] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4da3ef97f9]
[strallc:1631306] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4da3e9a628]
[strallc:1631306] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4da3e9dc2d]
[strallc:1631306] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4da3e9dea9]
[strallc:1631306] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4da94afd23]
[strallc:1631306] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4da9f3948f]
[strallc:1631306] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4da9f48d75]
[strallc:1631306] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4db27c9da5]
[strallc:1631306] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4db27ca285]
[strallc:1631306] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55faf1a7fd6e]
[strallc:1631306] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4da9fe01cb]
[strallc:1631306] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4da9fe6183]
[strallc:1631306] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4da9fe8093]
[strallc:1631306] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4da9fe8c57]
[strallc:1631306] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55faf1a7b8df]
[strallc:1631306] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4da8e29d90]
[strallc:1631306] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4da8e29e40]
[strallc:1631306] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55faf1a7b9d5]
[strallc:1631306] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 14 03:52 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.56e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000154 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000112 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.61e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.38e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.27e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.06e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.11e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.19e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.17e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.57e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.72e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000152 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.76e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.34e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (5.12e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (5.36e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (5.3e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.95e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.37e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.94e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.84e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.76e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.71e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.74e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.7e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.71e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.74e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.72e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.37e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.82e-05 sec)

Total Time: 0.00194 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 14 03:52 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000221 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.88e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000186 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00143 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000151 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00145 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000137 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000356 sec)

Total Time: 0.00411 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 14 03:52 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runMaterialBasisUnitTests" start time: Nov 14 03:52 MST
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

[Passed] (0.000479 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000155 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000139 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000153 sec)

Total Time: 0.00107 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 14 03:52 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runReadDataUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.32e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.94e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.2e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.23e-05 sec)
[strallc:1631334] *** Process received signal ***
[strallc:1631334] Signal: Floating point exception (8)
[strallc:1631334] Signal code: Invalid floating point operation (7)
[strallc:1631334] Failing at address: 0x7f3493d48120
[strallc:1631334] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3499242520]
[strallc:1631334] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3493d48120]
[strallc:1631334] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3493cc8c1a]
[strallc:1631334] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3493d683e3]
[strallc:1631334] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3493a64a13]
[strallc:1631334] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3493b20ce5]
[strallc:1631334] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f34940f02c3]
[strallc:1631334] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f34940f97f9]
[strallc:1631334] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f349409a628]
[strallc:1631334] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f349409dc2d]
[strallc:1631334] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f349409dea9]
[strallc:1631334] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f34998afd23]
[strallc:1631334] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f349a37848f]
[strallc:1631334] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f349a387d75]
[strallc:1631334] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f34a2afbda5]
[strallc:1631334] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f34a2afc285]
[strallc:1631334] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55cc6e9b0927]
[strallc:1631334] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f349a3e01cb]
[strallc:1631334] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f349a3e6183]
[strallc:1631334] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f349a3e8093]
[strallc:1631334] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f349a3e8c57]
[strallc:1631334] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ReadDataUnitTests(main+0x4f)[0x55cc6e9ac57f]
[strallc:1631334] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3499229d90]
[strallc:1631334] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3499229e40]
[strallc:1631334] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ReadDataUnitTests(_start+0x25)[0x55cc6e9ac675]
[strallc:1631334] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 14 03:52 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:1631341] *** Process received signal ***
[strallc:1631341] Signal: Floating point exception (8)
[strallc:1631341] Signal code: Invalid floating point operation (7)
[strallc:1631341] Failing at address: 0x7f0c69948120
[strallc:1631341] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0c6ec42520]
[strallc:1631341] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0c69948120]
[strallc:1631341] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0c698c8c1a]
[strallc:1631341] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0c699683e3]
[strallc:1631341] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0c69664a13]
[strallc:1631341] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0c69720ce5]
[strallc:1631341] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0c69cf02c3]
[strallc:1631341] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0c69cf97f9]
[strallc:1631341] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0c69c9a628]
[strallc:1631341] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0c69c9dc2d]
[strallc:1631341] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0c69c9dea9]
[strallc:1631341] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0c6fd10d23]
[strallc:1631341] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0c6fd9748f]
[strallc:1631341] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0c6fda6d75]
[strallc:1631341] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0c787b6da5]
[strallc:1631341] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0c787b7285]
[strallc:1631341] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x564066e3db82]
[strallc:1631341] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0c787831cb]
[strallc:1631341] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0c78789183]
[strallc:1631341] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0c7878b093]
[strallc:1631341] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0c7878bc57]
[strallc:1631341] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x564066e3b3df]
[strallc:1631341] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0c6ec29d90]
[strallc:1631341] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0c6ec29e40]
[strallc:1631341] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x564066e3b4d5]
[strallc:1631341] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 14 03:52 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runElementUnitTests" start time: Nov 14 03:52 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.28e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.06e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.06e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.14e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.12e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.24e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.48e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.85e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.03e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.9e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.46e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.06e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.39e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.86e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000178 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000181 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.6e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.04e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.95e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.05e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.02e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000134 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.54e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.26e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.67e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.47e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.12e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (1.48e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.54e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.02e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.1e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.7e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.62e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.52e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.99e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.31e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.74e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.11e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.03e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.33e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.99e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.05e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.37e-05 sec)
[strallc:1631348] *** Process received signal ***
[strallc:1631348] Signal: Floating point exception (8)
[strallc:1631348] Signal code: Invalid floating point operation (7)
[strallc:1631348] Failing at address: 0x7f3a90f48120
[strallc:1631348] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3a9f242520]
[strallc:1631348] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3a90f48120]
[strallc:1631348] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3a90ec8c1a]
[strallc:1631348] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3a90f683e3]
[strallc:1631348] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3a90c64a13]
[strallc:1631348] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3a90d20ce5]
[strallc:1631348] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3a912b52c3]
[strallc:1631348] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3a912be7f9]
[strallc:1631348] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3a9125f628]
[strallc:1631348] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3a91262c2d]
[strallc:1631348] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3a91262ea9]
[strallc:1631348] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3a9f841d23]
[strallc:1631348] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3a9fd3a48f]
[strallc:1631348] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3a9fd49d75]
[strallc:1631348] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3a9ffe9da5]
[strallc:1631348] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3a9ffea285]
[strallc:1631348] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fdc14359a8]
[strallc:1631348] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3a9fe8f1cb]
[strallc:1631348] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3a9fe95183]
[strallc:1631348] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3a9fe97093]
[strallc:1631348] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3a9fe97c57]
[strallc:1631348] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElementUnitTests(main+0x4f)[0x55fdc140be9f]
[strallc:1631348] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3a9f229d90]
[strallc:1631348] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3a9f229e40]
[strallc:1631348] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElementUnitTests(_start+0x25)[0x55fdc140bf95]
[strallc:1631348] *** End of error message ***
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
"runElementUnitTests" end time: Nov 14 03:53 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.1e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000688 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000168 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.53e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.62e-05 sec)

Total Time: 0.0011 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 14 03:53 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runTensorNormUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.63e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000372 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000132 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000105 sec)

Total Time: 0.000754 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 14 03:53 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.92e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (7.35e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (3.73e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (2.28e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (2.3e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.6e-05 sec)

Total Time: 0.000169 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 14 03:53 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runThermostaticUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.74e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000224 sec)
[strallc:1631376] *** Process received signal ***
[strallc:1631376] Signal: Floating point exception (8)
[strallc:1631376] Signal code: Invalid floating point operation (7)
[strallc:1631376] Failing at address: 0x7f944c348120
[strallc:1631376] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9451642520]
[strallc:1631376] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f944c348120]
[strallc:1631376] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f944c2c8c1a]
[strallc:1631376] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f944c3683e3]
[strallc:1631376] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f944c064a13]
[strallc:1631376] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f944c120ce5]
[strallc:1631376] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f944c6f02c3]
[strallc:1631376] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f944c6f97f9]
[strallc:1631376] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f944c69a628]
[strallc:1631376] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f944c69dc2d]
[strallc:1631376] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f944c69dea9]
[strallc:1631376] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9451d96d23]
[strallc:1631376] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f945271c48f]
[strallc:1631376] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f945272bd75]
[strallc:1631376] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f945b057da5]
[strallc:1631376] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f945b058285]
[strallc:1631376] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55bf2bd5ac78]
[strallc:1631376] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f945aefd1cb]
[strallc:1631376] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f945af03183]
[strallc:1631376] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f945af05093]
[strallc:1631376] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f945af05c57]
[strallc:1631376] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55bf2bd4a1ef]
[strallc:1631376] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9451629d90]
[strallc:1631376] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9451629e40]
[strallc:1631376] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55bf2bd4a2e5]
[strallc:1631376] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 14 03:53 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runElastostaticUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.06e-06)

Running unit tests ...

[strallc:1631383] *** Process received signal ***
[strallc:1631383] Signal: Floating point exception (8)
[strallc:1631383] Signal code: Invalid floating point operation (7)
[strallc:1631383] Failing at address: 0x7f327dd48120
[strallc:1631383] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3283042520]
[strallc:1631383] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f327dd48120]
[strallc:1631383] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f327dcc8c1a]
[strallc:1631383] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f327dd683e3]
[strallc:1631383] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f327da64a13]
[strallc:1631383] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f327db20ce5]
[strallc:1631383] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f327e0f02c3]
[strallc:1631383] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f327e0f97f9]
[strallc:1631383] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f327e09a628]
[strallc:1631383] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f327e09dc2d]
[strallc:1631383] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f327e09dea9]
[strallc:1631383] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f32836afd23]
[strallc:1631383] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f328417848f]
[strallc:1631383] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3284187d75]
[strallc:1631383] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f328ca19da5]
[strallc:1631383] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f328ca1a285]
[strallc:1631383] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55b8214e8323]
[strallc:1631383] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f32841e01cb]
[strallc:1631383] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f32841e6183]
[strallc:1631383] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f32841e8093]
[strallc:1631383] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f32841e8c57]
[strallc:1631383] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55b8214d811f]
[strallc:1631383] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3283029d90]
[strallc:1631383] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3283029e40]
[strallc:1631383] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55b8214d8215]
[strallc:1631383] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 14 03:53 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.97e-06)

Running unit tests ...

[strallc:1631390] *** Process received signal ***
[strallc:1631390] Signal: Floating point exception (8)
[strallc:1631390] Signal code: Invalid floating point operation (7)
[strallc:1631390] Failing at address: 0x7f8340f48120
[strallc:1631390] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8346242520]
[strallc:1631390] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8340f48120]
[strallc:1631390] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8340ec8c1a]
[strallc:1631390] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8340f683e3]
[strallc:1631390] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8340c64a13]
[strallc:1631390] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8340d20ce5]
[strallc:1631390] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f83412f02c3]
[strallc:1631390] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f83412f97f9]
[strallc:1631390] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f834129a628]
[strallc:1631390] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f834129dc2d]
[strallc:1631390] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f834129dea9]
[strallc:1631390] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8346d73d23]
[strallc:1631390] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8346de848f]
[strallc:1631390] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8346df7d75]
[strallc:1631390] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f834fd11da5]
[strallc:1631390] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f834fd12285]
[strallc:1631390] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5634c1cd2273]
[strallc:1631390] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f834fcde1cb]
[strallc:1631390] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f834fce4183]
[strallc:1631390] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f834fce6093]
[strallc:1631390] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f834fce6c57]
[strallc:1631390] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5634c1cbd95f]
[strallc:1631390] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8346229d90]
[strallc:1631390] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8346229e40]
[strallc:1631390] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5634c1cbda55]
[strallc:1631390] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 14 03:53 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runThermoelasticUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

[strallc:1631397] *** Process received signal ***
[strallc:1631397] Signal: Floating point exception (8)
[strallc:1631397] Signal code: Invalid floating point operation (7)
[strallc:1631397] Failing at address: 0x7f79ded48120
[strallc:1631397] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f79e4042520]
[strallc:1631397] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f79ded48120]
[strallc:1631397] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f79decc8c1a]
[strallc:1631397] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f79ded683e3]
[strallc:1631397] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f79dea64a13]
[strallc:1631397] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f79deb20ce5]
[strallc:1631397] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f79df0f02c3]
[strallc:1631397] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f79df0f97f9]
[strallc:1631397] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f79df09a628]
[strallc:1631397] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f79df09dc2d]
[strallc:1631397] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f79df09dea9]
[strallc:1631397] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f79e4796d23]
[strallc:1631397] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f79e512048f]
[strallc:1631397] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f79e512fd75]
[strallc:1631397] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f79eda71540]
[strallc:1631397] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x557bc0dbbc89]
[strallc:1631397] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f79ed9191cb]
[strallc:1631397] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f79ed91f183]
[strallc:1631397] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f79ed921093]
[strallc:1631397] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f79ed921c57]
[strallc:1631397] [20] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x557bc0db890f]
[strallc:1631397] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f79e4029d90]
[strallc:1631397] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f79e4029e40]
[strallc:1631397] [23] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x557bc0db8a05]
[strallc:1631397] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 14 03:53 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runAugLagStressUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.25e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.88e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.25e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.1e-05 sec)
[strallc:1631404] *** Process received signal ***
[strallc:1631404] Signal: Floating point exception (8)
[strallc:1631404] Signal code: Invalid floating point operation (7)
[strallc:1631404] Failing at address: 0x7f481f148120
[strallc:1631404] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4825642520]
[strallc:1631404] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f481f148120]
[strallc:1631404] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f481f0c8c1a]
[strallc:1631404] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f481f1683e3]
[strallc:1631404] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f481ee64a13]
[strallc:1631404] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f481ef20ce5]
[strallc:1631404] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f481f4f02c3]
[strallc:1631404] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f481f4f97f9]
[strallc:1631404] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f481f49a628]
[strallc:1631404] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f481f49dc2d]
[strallc:1631404] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f481f49dea9]
[strallc:1631404] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4826196d23]
[strallc:1631404] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f482f6b948f]
[strallc:1631404] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f482f6c8d75]
[strallc:1631404] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f482f799da5]
[strallc:1631404] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f482f79a285]
[strallc:1631404] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d63351f138]
[strallc:1631404] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f482f7661cb]
[strallc:1631404] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f482f76c183]
[strallc:1631404] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f482f76e093]
[strallc:1631404] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f482f76ec57]
[strallc:1631404] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55d63351579f]
[strallc:1631404] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4825629d90]
[strallc:1631404] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4825629e40]
[strallc:1631404] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55d633515895]
[strallc:1631404] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 14 03:53 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runElectrostaticsUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.83e-06)

Running unit tests ...

[strallc:1631411] *** Process received signal ***
[strallc:1631411] Signal: Floating point exception (8)
[strallc:1631411] Signal code: Invalid floating point operation (7)
[strallc:1631411] Failing at address: 0x7f92bc548120
[strallc:1631411] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f92c1842520]
[strallc:1631411] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f92bc548120]
[strallc:1631411] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f92bc4c8c1a]
[strallc:1631411] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f92bc5683e3]
[strallc:1631411] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f92bc264a13]
[strallc:1631411] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f92bc320ce5]
[strallc:1631411] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f92bc8f02c3]
[strallc:1631411] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f92bc8f97f9]
[strallc:1631411] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f92bc89a628]
[strallc:1631411] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f92bc89dc2d]
[strallc:1631411] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f92bc89dea9]
[strallc:1631411] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f92c2927d23]
[strallc:1631411] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f92c29a948f]
[strallc:1631411] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f92c29b8d75]
[strallc:1631411] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f92cb2ecda5]
[strallc:1631411] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f92cb2ed285]
[strallc:1631411] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561bdffed748]
[strallc:1631411] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f92c2ab91cb]
[strallc:1631411] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f92c2abf183]
[strallc:1631411] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f92c2ac1093]
[strallc:1631411] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f92c2ac1c57]
[strallc:1631411] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x561bdffe890f]
[strallc:1631411] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f92c1829d90]
[strallc:1631411] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f92c1829e40]
[strallc:1631411] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x561bdffe8a05]
[strallc:1631411] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 14 03:53 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runElectroelasticUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.26e-06)

Running unit tests ...

[strallc:1631418] *** Process received signal ***
[strallc:1631418] Signal: Floating point exception (8)
[strallc:1631418] Signal code: Invalid floating point operation (7)
[strallc:1631418] Failing at address: 0x7f69d1f48120
[strallc:1631418] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f69d7242520]
[strallc:1631418] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f69d1f48120]
[strallc:1631418] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f69d1ec8c1a]
[strallc:1631418] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f69d1f683e3]
[strallc:1631418] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f69d1c64a13]
[strallc:1631418] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f69d1d20ce5]
[strallc:1631418] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f69d22f02c3]
[strallc:1631418] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f69d22f97f9]
[strallc:1631418] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f69d229a628]
[strallc:1631418] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f69d229dc2d]
[strallc:1631418] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f69d229dea9]
[strallc:1631418] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f69d8334d23]
[strallc:1631418] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f69d83a948f]
[strallc:1631418] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f69d83b8d75]
[strallc:1631418] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f69e0cf3da5]
[strallc:1631418] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f69e0cf4285]
[strallc:1631418] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55ee22fc3ed3]
[strallc:1631418] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f69d84b91cb]
[strallc:1631418] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f69d84bf183]
[strallc:1631418] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f69d84c1093]
[strallc:1631418] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f69d84c1c57]
[strallc:1631418] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55ee22fc1f5f]
[strallc:1631418] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f69d7229d90]
[strallc:1631418] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f69d7229e40]
[strallc:1631418] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55ee22fc2055]
[strallc:1631418] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 14 03:53 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

Running unit tests ...

[strallc:1631425] *** Process received signal ***
[strallc:1631425] Signal: Floating point exception (8)
[strallc:1631425] Signal code: Invalid floating point operation (7)
[strallc:1631425] Failing at address: 0x7f4e96148120
[strallc:1631425] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4e9b442520]
[strallc:1631425] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4e96148120]
[strallc:1631425] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4e960c8c1a]
[strallc:1631425] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4e961683e3]
[strallc:1631425] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4e95e64a13]
[strallc:1631425] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4e95f20ce5]
[strallc:1631425] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4e964f02c3]
[strallc:1631425] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4e964f97f9]
[strallc:1631425] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4e9649a628]
[strallc:1631425] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4e9649dc2d]
[strallc:1631425] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4e9649dea9]
[strallc:1631425] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4e9bf96d23]
[strallc:1631425] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4ea4ea548f]
[strallc:1631425] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4ea4eb4d75]
[strallc:1631425] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f4ea4f83540]
[strallc:1631425] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5654329da562]
[strallc:1631425] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4ea4f521cb]
[strallc:1631425] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4ea4f58183]
[strallc:1631425] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4ea4f5a093]
[strallc:1631425] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4ea4f5ac57]
[strallc:1631425] [20] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5654329d884f]
[strallc:1631425] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4e9b429d90]
[strallc:1631425] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4e9b429e40]
[strallc:1631425] [23] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5654329d8945]
[strallc:1631425] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 14 03:53 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.82e-06)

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
             time for copying A into supernodes:                0.000032 s
             time for numeric factorization:                    0.000192 s
             total time spent:                                  0.000224 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000049 s

TachoSolver: Release
====================
[Passed] (0.000762 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000193 sec)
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
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000007 s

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
[Passed] (0.000159 sec)
[strallc:1631432] *** Process received signal ***
[strallc:1631432] Signal: Floating point exception (8)
[strallc:1631432] Signal code: Invalid floating point operation (7)
[strallc:1631432] Failing at address: 0x7f0be5748120
[strallc:1631432] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0beb842520]
[strallc:1631432] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0be5748120]
[strallc:1631432] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0be56c8c1a]
[strallc:1631432] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0be57683e3]
[strallc:1631432] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0be5464a13]
[strallc:1631432] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0be5520ce5]
[strallc:1631432] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0be5af02c3]
[strallc:1631432] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0be5af97f9]
[strallc:1631432] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0be5a9a628]
[strallc:1631432] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0be5a9dc2d]
[strallc:1631432] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0be5a9dea9]
[strallc:1631432] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0bec908d23]
[strallc:1631432] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0bec98a48f]
[strallc:1631432] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0bec999d75]
[strallc:1631432] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0bf5f1ada5]
[strallc:1631432] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0bf5f1b285]
[strallc:1631432] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55b094780b56]
[strallc:1631432] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0bf5ee51cb]
[strallc:1631432] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0bf5eeb183]
[strallc:1631432] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0bf5eed093]
[strallc:1631432] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0bf5eedc57]
[strallc:1631432] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55b094772fff]
[strallc:1631432] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0beb829d90]
[strallc:1631432] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0beb829e40]
[strallc:1631432] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55b0947730f5]
[strallc:1631432] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 14 03:53 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.52e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000246 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (7.42e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000131 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (5.36e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.08e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.72e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.57e-05 sec)
[strallc:1631439] *** Process received signal ***
[strallc:1631439] Signal: Floating point exception (8)
[strallc:1631439] Signal code: Invalid floating point operation (7)
[strallc:1631439] Failing at address: 0x7f9687b48120
[strallc:1631439] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f968e042520]
[strallc:1631439] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9687b48120]
[strallc:1631439] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9687ac8c1a]
[strallc:1631439] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9687b683e3]
[strallc:1631439] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9687864a13]
[strallc:1631439] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9687920ce5]
[strallc:1631439] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9687ef02c3]
[strallc:1631439] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9687ef97f9]
[strallc:1631439] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9687e9a628]
[strallc:1631439] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9687e9dc2d]
[strallc:1631439] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9687e9dea9]
[strallc:1631439] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f968e796d23]
[strallc:1631439] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f968f83148f]
[strallc:1631439] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f968f840d75]
[strallc:1631439] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f96980d1da5]
[strallc:1631439] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f96980d2285]
[strallc:1631439] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55efcdc45ca8]
[strallc:1631439] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f968f8b91cb]
[strallc:1631439] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f968f8bf183]
[strallc:1631439] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f968f8c1093]
[strallc:1631439] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f968f8c1c57]
[strallc:1631439] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55efcdc3ce1f]
[strallc:1631439] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f968e029d90]
[strallc:1631439] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f968e029e40]
[strallc:1631439] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55efcdc3cf15]
[strallc:1631439] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 14 03:53 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.26e-06)

Running unit tests ...

[strallc:1631446] *** Process received signal ***
[strallc:1631446] Signal: Floating point exception (8)
[strallc:1631446] Signal code: Invalid floating point operation (7)
[strallc:1631446] Failing at address: 0x7f0962948120
[strallc:1631446] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0968e42520]
[strallc:1631446] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0962948120]
[strallc:1631446] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f09628c8c1a]
[strallc:1631446] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f09629683e3]
[strallc:1631446] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0962664a13]
[strallc:1631446] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0962720ce5]
[strallc:1631446] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0962cf02c3]
[strallc:1631446] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0962cf97f9]
[strallc:1631446] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0962c9a628]
[strallc:1631446] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0962c9dc2d]
[strallc:1631446] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0962c9dea9]
[strallc:1631446] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0969596d23]
[strallc:1631446] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f096a63148f]
[strallc:1631446] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f096a640d75]
[strallc:1631446] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0972f68da5]
[strallc:1631446] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0972f69285]
[strallc:1631446] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55b80e11a80f]
[strallc:1631446] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f096a6b91cb]
[strallc:1631446] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f096a6bf183]
[strallc:1631446] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f096a6c1093]
[strallc:1631446] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f096a6c1c57]
[strallc:1631446] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b80e116d5f]
[strallc:1631446] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0968e29d90]
[strallc:1631446] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0968e29e40]
[strallc:1631446] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b80e116e55]
[strallc:1631446] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 14 03:53 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.89e-06)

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
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000066 s
             total time spent:                                  0.000103 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000016 s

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
[Passed] (0.00892 sec)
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
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000015 s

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
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000014 s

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
[Passed] (0.00521 sec)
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
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.062995e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.245455e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.646964e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.853252e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.277945e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.698407e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.300279e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.685044e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.425662e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.253995e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.125029e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.234458e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.621976e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.336024e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.015791e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.349882e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.726296e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.444690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.538936e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.515540e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.509145e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.372959e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.392375e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.616306e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.486049e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.72146758e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     1.12976295e-12
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.44506629e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     4.29842828e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     3.83339582e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     3.99526634e-09
TachoSolver: Release
====================
[Passed] (0.0184 sec)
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
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000012 s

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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.00391 sec)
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
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000028 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000011 s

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
[Passed] (0.00394 sec)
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
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.522644e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.584753e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.404955e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.914751e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.364472e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.555530e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.340575e-12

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.403888e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.733150e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.356918e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.568502e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.604255e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.494182e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.472085e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.175919e-12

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.229037e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.763358e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.537313e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.920590e-12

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.430868e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.160222e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857570e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.642089e-12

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.649669e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.837002e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     7.86481991e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     6.36823927e-13
1.00000000e-03     2.24863477e+00     2.24863477e+00     7.88924481e-12
1.00000000e-04     2.24863477e+00     2.24863477e+00     1.42953205e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     9.09538223e-10
1.00000000e-06     2.24863477e+00     2.24863480e+00     2.74660734e-08
TachoSolver: Release
====================
[Passed] (0.0182 sec)

Total Time: 0.0587 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 14 03:53 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.32e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.34e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.72e-05 sec)
[strallc:1631460] *** Process received signal ***
[strallc:1631460] Signal: Floating point exception (8)
[strallc:1631460] Signal code: Invalid floating point operation (7)
[strallc:1631460] Failing at address: 0x7fc854d48120
[strallc:1631460] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc85a042520]
[strallc:1631460] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc854d48120]
[strallc:1631460] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc854cc8c1a]
[strallc:1631460] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc854d683e3]
[strallc:1631460] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc854a64a13]
[strallc:1631460] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc854b20ce5]
[strallc:1631460] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc8550f02c3]
[strallc:1631460] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc8550f97f9]
[strallc:1631460] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc85509a628]
[strallc:1631460] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc85509dc2d]
[strallc:1631460] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc85509dea9]
[strallc:1631460] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc85ab96d23]
[strallc:1631460] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc85b12e48f]
[strallc:1631460] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc85b13dd75]
[strallc:1631460] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc863b4dda5]
[strallc:1631460] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc863b4e285]
[strallc:1631460] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5648386ab74b]
[strallc:1631460] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc863b1a1cb]
[strallc:1631460] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc863b20183]
[strallc:1631460] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc863b22093]
[strallc:1631460] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc863b22c57]
[strallc:1631460] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x56483869b29f]
[strallc:1631460] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc85a029d90]
[strallc:1631460] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc85a029e40]
[strallc:1631460] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x56483869b395]
[strallc:1631460] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 14 03:53 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.03e-06)

Running unit tests ...

[strallc:1631467] *** Process received signal ***
[strallc:1631467] Signal: Floating point exception (8)
[strallc:1631467] Signal code: Invalid floating point operation (7)
[strallc:1631467] Failing at address: 0x7fdf16b48120
[strallc:1631467] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdf1be42520]
[strallc:1631467] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdf16b48120]
[strallc:1631467] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdf16ac8c1a]
[strallc:1631467] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdf16b683e3]
[strallc:1631467] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdf16864a13]
[strallc:1631467] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdf16920ce5]
[strallc:1631467] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdf16ef02c3]
[strallc:1631467] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdf16ef97f9]
[strallc:1631467] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdf16e9a628]
[strallc:1631467] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdf16e9dc2d]
[strallc:1631467] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdf16e9dea9]
[strallc:1631467] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdf1c996d23]
[strallc:1631467] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdf2589b48f]
[strallc:1631467] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdf258aad75]
[strallc:1631467] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdf2597bda5]
[strallc:1631467] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdf2597c285]
[strallc:1631467] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563b6843c888]
[strallc:1631467] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdf259481cb]
[strallc:1631467] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdf2594e183]
[strallc:1631467] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdf25950093]
[strallc:1631467] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdf25950c57]
[strallc:1631467] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x563b6841eaef]
[strallc:1631467] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdf1be29d90]
[strallc:1631467] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdf1be29e40]
[strallc:1631467] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x563b6841ebe5]
[strallc:1631467] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 14 03:53 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

Running unit tests ...

[strallc:1631474] *** Process received signal ***
[strallc:1631474] Signal: Floating point exception (8)
[strallc:1631474] Signal code: Invalid floating point operation (7)
[strallc:1631474] Failing at address: 0x7fad55948120
[strallc:1631474] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fad5be42520]
[strallc:1631474] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fad55948120]
[strallc:1631474] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fad558c8c1a]
[strallc:1631474] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fad559683e3]
[strallc:1631474] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fad55664a13]
[strallc:1631474] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-oamdiaksklcr2s3x6d7xopjmblewpptx/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fad55720ce5]
[strallc:1631474] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fad55cf02c3]
[strallc:1631474] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fad55cf97f9]
[strallc:1631474] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fad55c9a628]
[strallc:1631474] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fad55c9dc2d]
[strallc:1631474] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-ujvo5s26rjqba6u55jhekcajd2xmrecf/lib/libnetcdf.so.19(nc__create+0x19)[0x7fad55c9dea9]
[strallc:1631474] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libexodus.so.14(ex_create_int+0x83)[0x7fad5c973d23]
[strallc:1631474] [12] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fad5c9e848f]
[strallc:1631474] [13] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fad5c9f7d75]
[strallc:1631474] [14] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fad65f24da5]
[strallc:1631474] [15] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fad65f25285]
[strallc:1631474] [16] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x56304b350033]
[strallc:1631474] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fad65ef11cb]
[strallc:1631474] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fad65ef7183]
[strallc:1631474] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fad65ef9093]
[strallc:1631474] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-rdk3aicyxgzwy7bdmoddksxqkcy3jzwe/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fad65ef9c57]
[strallc:1631474] [21] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x56304b347bef]
[strallc:1631474] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fad5be29d90]
[strallc:1631474] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fad5be29e40]
[strallc:1631474] [24] /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x56304b347ce5]
[strallc:1631474] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 14 03:53 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runTachoSolverUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.09e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.9333e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.181e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000200 s
             total time spent:                                  0.000217 s

ExternalInterface:: factorize time 0.000233212
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000046 s
             total time spent:                                  0.000052 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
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

tacho:: solve time (10) = 0.000264756
tacho:: relative error = 7.00135e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000002 s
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

tacho:: solve time (10) = 0.000179403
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

ExternalInterface:: analyze time 9.612e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.518e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000098 s
             total time spent:                                  0.000099 s

ExternalInterface:: factorize time 0.000113053
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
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

tacho:: solve time (10) = 0.00018363
tacho:: relative error = 1.59389e-16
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

tacho:: solve time (10) = 0.000187511
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.0014 sec)

Total Time: 0.00149 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 14 03:53 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-xtgkhx2cdapbyfiiuca2vov2oue4xeio/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests
"runMeshMapUnitTests" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.25e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0141 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00671 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00112 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00527 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.02e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.9e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00353 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00345 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.0033 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 1.85037e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 2.77556e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 1.85037e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 1.85037e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(2*ry-tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.6, 0.6) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(0.8, 0.8) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(tInField_host(i), tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 [FAILED]  (0.00122 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00364 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00349 sec)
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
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
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00359 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.1 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.39 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[40426,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.66 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 14 03:53 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-66ys7ah/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 14 03:53 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (9e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (9e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (6.6e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000101 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.7e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (4e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.2e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.4e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.8e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.8e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.5e-05 sec)

Total Time: 0.0006 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 14 03:53 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 14 03:53 MST
