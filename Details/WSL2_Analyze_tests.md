Start testing: Dec 20 04:13 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoMathHelpersUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.9e-06)

Running unit tests ...

[GlenDows:944398] *** Process received signal ***
[GlenDows:944398] Signal: Floating point exception (8)
[GlenDows:944398] Signal code: Invalid floating point operation (7)
[GlenDows:944398] Failing at address: 0x7f81752afc48
[GlenDows:944398] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f817a37b520]
[GlenDows:944398] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f81752afc48]
[GlenDows:944398] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f817522f88a]
[GlenDows:944398] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f81752cfe53]
[GlenDows:944398] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8174fc7ab3]
[GlenDows:944398] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8175084c15]
[GlenDows:944398] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8175493303]
[GlenDows:944398] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f817549c879]
[GlenDows:944398] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f817543d628]
[GlenDows:944398] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f8175440c14]
[GlenDows:944398] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8175440e99]
[GlenDows:944398] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8178834cf3]
[GlenDows:944398] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f817a31d64f]
[GlenDows:944398] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f817a32c895]
[GlenDows:944398] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f8183ae0d82]
[GlenDows:944398] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8183ae1255]
[GlenDows:944398] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoMathHelpersUnitTests(+0x68f6f)[0x5578292d4f6f]
[GlenDows:944398] [17] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5578292d678d]
[GlenDows:944398] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f817acabceb]
[GlenDows:944398] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f817acb1c63]
[GlenDows:944398] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f817acb3b03]
[GlenDows:944398] [21] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f817acb46e7]
[GlenDows:944398] [22] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5578292acb8f]
[GlenDows:944398] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f817a362d90]
[GlenDows:944398] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f817a362e40]
[GlenDows:944398] [25] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5578292acc85]
[GlenDows:944398] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Dec 20 04:13 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BLASUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runBLASUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.00013 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (0.000429 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000144 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (2.94e-05 sec)
[GlenDows:944405] *** Process received signal ***
[GlenDows:944405] Signal: Floating point exception (8)
[GlenDows:944405] Signal code: Invalid floating point operation (7)
[GlenDows:944405] Failing at address: 0x7f88cde42c48
[GlenDows:944405] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f88dd2e7520]
[GlenDows:944405] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f88cde42c48]
[GlenDows:944405] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f88cddc288a]
[GlenDows:944405] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f88cde62e53]
[GlenDows:944405] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f88cdb5aab3]
[GlenDows:944405] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f88cdc17c15]
[GlenDows:944405] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f88ce026303]
[GlenDows:944405] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f88ce02f879]
[GlenDows:944405] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f88cdfd0628]
[GlenDows:944405] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f88cdfd3c14]
[GlenDows:944405] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f88cdfd3e99]
[GlenDows:944405] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f88d1571cf3]
[GlenDows:944405] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f88d4aa064f]
[GlenDows:944405] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f88d4aaf895]
[GlenDows:944405] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f88de245d82]
[GlenDows:944405] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f88de246255]
[GlenDows:944405] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5647bf015c98]
[GlenDows:944405] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f88ddc17ceb]
[GlenDows:944405] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f88ddc1dc63]
[GlenDows:944405] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f88ddc1fb03]
[GlenDows:944405] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f88ddc206e7]
[GlenDows:944405] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BLASUnitTests(main+0x4f)[0x5647bf0139af]
[GlenDows:944405] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f88dd2ced90]
[GlenDows:944405] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f88dd2cee40]
[GlenDows:944405] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BLASUnitTests(_start+0x25)[0x5647bf013aa5]
[GlenDows:944405] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.13 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Dec 20 04:13 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroThermalUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runElectroThermalUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

[GlenDows:944412] *** Process received signal ***
[GlenDows:944412] Signal: Floating point exception (8)
[GlenDows:944412] Signal code: Invalid floating point operation (7)
[GlenDows:944412] Failing at address: 0x7f7f90e7cc48
[GlenDows:944412] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7f95f48520]
[GlenDows:944412] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f7f90e7cc48]
[GlenDows:944412] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7f90dfc88a]
[GlenDows:944412] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7f90e9ce53]
[GlenDows:944412] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7f90b94ab3]
[GlenDows:944412] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7f90c51c15]
[GlenDows:944412] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7f91060303]
[GlenDows:944412] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7f91069879]
[GlenDows:944412] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7f9100a628]
[GlenDows:944412] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f7f9100dc14]
[GlenDows:944412] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7f9100de99]
[GlenDows:944412] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7f94401cf3]
[GlenDows:944412] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7f95eea64f]
[GlenDows:944412] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f7f95ef9895]
[GlenDows:944412] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f7f9f6add82]
[GlenDows:944412] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7f9f6ae255]
[GlenDows:944412] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55f96f3216f2]
[GlenDows:944412] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7f96878ceb]
[GlenDows:944412] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7f9687ec63]
[GlenDows:944412] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f7f96880b03]
[GlenDows:944412] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7f968816e7]
[GlenDows:944412] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55f96f31f43f]
[GlenDows:944412] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7f95f2fd90]
[GlenDows:944412] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7f95f2fe40]
[GlenDows:944412] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55f96f31f535]
[GlenDows:944412] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.13 sec
----------------------------------------------------------
Test Failed.
"runElectroThermalUnitTests" end time: Dec 20 04:13 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/EllipticNitscheUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.2e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000264 sec)
[GlenDows:944419] *** Process received signal ***
[GlenDows:944419] Signal: Floating point exception (8)
[GlenDows:944419] Signal code: Invalid floating point operation (7)
[GlenDows:944419] Failing at address: 0x7f52c585fc48
[GlenDows:944419] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f52ca92b520]
[GlenDows:944419] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f52c585fc48]
[GlenDows:944419] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f52c57df88a]
[GlenDows:944419] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f52c587fe53]
[GlenDows:944419] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f52c5577ab3]
[GlenDows:944419] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f52c5634c15]
[GlenDows:944419] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f52c5a43303]
[GlenDows:944419] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f52c5a4c879]
[GlenDows:944419] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f52c59ed628]
[GlenDows:944419] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f52c59f0c14]
[GlenDows:944419] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f52c59f0e99]
[GlenDows:944419] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f52c8de4cf3]
[GlenDows:944419] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f52ca8cd64f]
[GlenDows:944419] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f52ca8dc895]
[GlenDows:944419] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f52d4090d82]
[GlenDows:944419] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f52d4091255]
[GlenDows:944419] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55cb5ab52d2e]
[GlenDows:944419] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f52cb25bceb]
[GlenDows:944419] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f52cb261c63]
[GlenDows:944419] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f52cb263b03]
[GlenDows:944419] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f52cb2646e7]
[GlenDows:944419] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55cb5ab4e96f]
[GlenDows:944419] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f52ca912d90]
[GlenDows:944419] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f52ca912e40]
[GlenDows:944419] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55cb5ab4ea65]
[GlenDows:944419] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.11 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Dec 20 04:13 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/LinearMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000132 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000137 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (5.34e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (0.000114 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (5.14e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.2e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.34e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (7.28e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.46e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.72e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.19e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000147 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.13e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.89e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (7.5e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.74e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (7.96e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.64e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (4.4e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.51e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6.92e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (7.03e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.44e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (7.52e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (7.09e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.33e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (7.52e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.61e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.17e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (9.12e-05 sec)

Total Time: 0.0033 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 20 04:13 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00017 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.39e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000124 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000892 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (9.98e-05 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000968 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (9.05e-05 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000309 sec)

Total Time: 0.00294 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 20 04:13 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/MaterialBasisUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runMaterialBasisUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000234 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (8.61e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (8.26e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (8.71e-05 sec)

Total Time: 0.000693 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.12 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 20 04:13 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ReadDataUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runReadDataUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (7.6e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.29e-05 sec)
[GlenDows:944447] *** Process received signal ***
[GlenDows:944447] Signal: Floating point exception (8)
[GlenDows:944447] Signal code: Invalid floating point operation (7)
[GlenDows:944447] Failing at address: 0x7f8a4e01ac48
[GlenDows:944447] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8a5320c520]
[GlenDows:944447] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f8a4e01ac48]
[GlenDows:944447] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8a4df9a88a]
[GlenDows:944447] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8a4e03ae53]
[GlenDows:944447] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8a4dd32ab3]
[GlenDows:944447] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8a4ddefc15]
[GlenDows:944447] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8a4e1fe303]
[GlenDows:944447] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8a4e207879]
[GlenDows:944447] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8a4e1a8628]
[GlenDows:944447] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f8a4e1abc14]
[GlenDows:944447] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8a4e1abe99]
[GlenDows:944447] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8a516c5cf3]
[GlenDows:944447] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8a531ae64f]
[GlenDows:944447] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f8a531bd895]
[GlenDows:944447] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f8a5c84bd82]
[GlenDows:944447] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8a5c84c255]
[GlenDows:944447] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5639c96baa57]
[GlenDows:944447] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8a53b3cceb]
[GlenDows:944447] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8a53b42c63]
[GlenDows:944447] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f8a53b44b03]
[GlenDows:944447] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8a53b456e7]
[GlenDows:944447] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ReadDataUnitTests(main+0x4f)[0x5639c96b657f]
[GlenDows:944447] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8a531f3d90]
[GlenDows:944447] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8a531f3e40]
[GlenDows:944447] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ReadDataUnitTests(_start+0x25)[0x5639c96b6675]
[GlenDows:944447] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Dec 20 04:13 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoSpatialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

[GlenDows:944454] *** Process received signal ***
[GlenDows:944454] Signal: Floating point exception (8)
[GlenDows:944454] Signal code: Invalid floating point operation (7)
[GlenDows:944454] Failing at address: 0x7f3f05be1c48
[GlenDows:944454] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3f0acad520]
[GlenDows:944454] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f3f05be1c48]
[GlenDows:944454] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3f05b6188a]
[GlenDows:944454] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3f05c01e53]
[GlenDows:944454] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3f058f9ab3]
[GlenDows:944454] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3f059b6c15]
[GlenDows:944454] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3f05dc5303]
[GlenDows:944454] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3f05dce879]
[GlenDows:944454] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3f05d6f628]
[GlenDows:944454] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f3f05d72c14]
[GlenDows:944454] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3f05d72e99]
[GlenDows:944454] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3f09166cf3]
[GlenDows:944454] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3f0ac4f64f]
[GlenDows:944454] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f3f0ac5e895]
[GlenDows:944454] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f3f14412d82]
[GlenDows:944454] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3f14413255]
[GlenDows:944454] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55a12f749b22]
[GlenDows:944454] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3f0b5ddceb]
[GlenDows:944454] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3f0b5e3c63]
[GlenDows:944454] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f3f0b5e5b03]
[GlenDows:944454] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3f0b5e66e7]
[GlenDows:944454] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55a12f7473bf]
[GlenDows:944454] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3f0ac94d90]
[GlenDows:944454] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3f0ac94e40]
[GlenDows:944454] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55a12f7474b5]
[GlenDows:944454] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.11 sec
----------------------------------------------------------
Test Failed.
"runPlatoSpatialModelUnitTests" end time: Dec 20 04:13 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElementUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runElementUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.1e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.2e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.75e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (3.26e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.85e-05 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.6e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (6.4e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.23e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.9e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.5e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.8e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.54e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.7e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000167 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000221 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.7e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.5e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.79e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.2e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.5e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000111 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (4.95e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.06e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.6e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.5e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.4e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.1e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.06e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.1e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.14e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (5.3e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.4e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.87e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.54e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.4e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.11e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.5e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.4e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.5e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.29e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (0.000107 sec)
[GlenDows:944461] *** Process received signal ***
[GlenDows:944461] Signal: Floating point exception (8)
[GlenDows:944461] Signal code: Invalid floating point operation (7)
[GlenDows:944461] Failing at address: 0x7f9fbbafdc48
[GlenDows:944461] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9fc9ccc520]
[GlenDows:944461] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f9fbbafdc48]
[GlenDows:944461] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9fbba7d88a]
[GlenDows:944461] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9fbbb1de53]
[GlenDows:944461] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9fbb815ab3]
[GlenDows:944461] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9fbb8d2c15]
[GlenDows:944461] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9fbbce1303]
[GlenDows:944461] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9fbbcea879]
[GlenDows:944461] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9fbbc8b628]
[GlenDows:944461] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f9fbbc8ec14]
[GlenDows:944461] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9fbbc8ee99]
[GlenDows:944461] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9fbf219cf3]
[GlenDows:944461] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9fc148564f]
[GlenDows:944461] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f9fc1494895]
[GlenDows:944461] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f9fca754d82]
[GlenDows:944461] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9fca755255]
[GlenDows:944461] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56031a2e3348]
[GlenDows:944461] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9fca5fcceb]
[GlenDows:944461] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9fca602c63]
[GlenDows:944461] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f9fca604b03]
[GlenDows:944461] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9fca6056e7]
[GlenDows:944461] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElementUnitTests(main+0x4f)[0x56031a2b8e6f]
[GlenDows:944461] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9fc9cb3d90]
[GlenDows:944461] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9fc9cb3e40]
[GlenDows:944461] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElementUnitTests(_start+0x25)[0x56031a2b8f65]
[GlenDows:944461] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.17 sec
----------------------------------------------------------
Test Failed.
"runElementUnitTests" end time: Dec 20 04:13 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/PlatoMathTypesUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.6e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000285 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (6.85e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (2.18e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (3.12e-05 sec)

Total Time: 0.000565 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 20 04:13 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/TensorNormUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runTensorNormUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.6e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000172 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (6.12e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (5.02e-05 sec)

Total Time: 0.000429 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 20 04:13 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.6e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.9e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.5e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.9e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.3e-06 sec)

Total Time: 0.000316 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 20 04:13 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runThermostaticUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000158 sec)
[GlenDows:944489] *** Process received signal ***
[GlenDows:944489] Signal: Floating point exception (8)
[GlenDows:944489] Signal code: Invalid floating point operation (7)
[GlenDows:944489] Failing at address: 0x7ff725de7c48
[GlenDows:944489] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff72aeb3520]
[GlenDows:944489] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff725de7c48]
[GlenDows:944489] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff725d6788a]
[GlenDows:944489] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff725e07e53]
[GlenDows:944489] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff725affab3]
[GlenDows:944489] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff725bbcc15]
[GlenDows:944489] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff725fcb303]
[GlenDows:944489] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff725fd4879]
[GlenDows:944489] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff725f75628]
[GlenDows:944489] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff725f78c14]
[GlenDows:944489] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff725f78e99]
[GlenDows:944489] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff72936ccf3]
[GlenDows:944489] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff72ae5564f]
[GlenDows:944489] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff72ae64895]
[GlenDows:944489] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7ff734618d82]
[GlenDows:944489] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff734619255]
[GlenDows:944489] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56524897c8e8]
[GlenDows:944489] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff72b7e3ceb]
[GlenDows:944489] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff72b7e9c63]
[GlenDows:944489] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff72b7ebb03]
[GlenDows:944489] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff72b7ec6e7]
[GlenDows:944489] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermostaticUnitTests(main+0x4f)[0x56524896c2af]
[GlenDows:944489] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff72ae9ad90]
[GlenDows:944489] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff72ae9ae40]
[GlenDows:944489] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermostaticUnitTests(_start+0x25)[0x56524896c3a5]
[GlenDows:944489] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Dec 20 04:13 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runElastostaticUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

[GlenDows:944496] *** Process received signal ***
[GlenDows:944496] Signal: Floating point exception (8)
[GlenDows:944496] Signal code: Invalid floating point operation (7)
[GlenDows:944496] Failing at address: 0x7f96f5b78c48
[GlenDows:944496] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f96fac44520]
[GlenDows:944496] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f96f5b78c48]
[GlenDows:944496] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f96f5af888a]
[GlenDows:944496] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f96f5b98e53]
[GlenDows:944496] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f96f5890ab3]
[GlenDows:944496] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f96f594dc15]
[GlenDows:944496] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f96f5d5c303]
[GlenDows:944496] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f96f5d65879]
[GlenDows:944496] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f96f5d06628]
[GlenDows:944496] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f96f5d09c14]
[GlenDows:944496] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f96f5d09e99]
[GlenDows:944496] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f96f90fdcf3]
[GlenDows:944496] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f96fabe664f]
[GlenDows:944496] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f96fabf5895]
[GlenDows:944496] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f97043a9d82]
[GlenDows:944496] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f97043aa255]
[GlenDows:944496] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5584a2111483]
[GlenDows:944496] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f96fb574ceb]
[GlenDows:944496] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f96fb57ac63]
[GlenDows:944496] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f96fb57cb03]
[GlenDows:944496] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f96fb57d6e7]
[GlenDows:944496] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5584a210130f]
[GlenDows:944496] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f96fac2bd90]
[GlenDows:944496] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f96fac2be40]
[GlenDows:944496] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5584a2101405]
[GlenDows:944496] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.11 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Dec 20 04:13 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/Elastic_Tet10UnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

[GlenDows:944503] *** Process received signal ***
[GlenDows:944503] Signal: Floating point exception (8)
[GlenDows:944503] Signal code: Invalid floating point operation (7)
[GlenDows:944503] Failing at address: 0x7f1b6d5a8c48
[GlenDows:944503] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1b72674520]
[GlenDows:944503] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f1b6d5a8c48]
[GlenDows:944503] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1b6d52888a]
[GlenDows:944503] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1b6d5c8e53]
[GlenDows:944503] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1b6d2c0ab3]
[GlenDows:944503] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1b6d37dc15]
[GlenDows:944503] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1b6d78c303]
[GlenDows:944503] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1b6d795879]
[GlenDows:944503] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1b6d736628]
[GlenDows:944503] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f1b6d739c14]
[GlenDows:944503] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1b6d739e99]
[GlenDows:944503] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1b70b2dcf3]
[GlenDows:944503] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1b7261664f]
[GlenDows:944503] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f1b72625895]
[GlenDows:944503] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f1b7bdd9d82]
[GlenDows:944503] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1b7bdda255]
[GlenDows:944503] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55c6ff4dc973]
[GlenDows:944503] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1b72fa4ceb]
[GlenDows:944503] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1b72faac63]
[GlenDows:944503] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f1b72facb03]
[GlenDows:944503] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1b72fad6e7]
[GlenDows:944503] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55c6ff4c7bcf]
[GlenDows:944503] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1b7265bd90]
[GlenDows:944503] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1b7265be40]
[GlenDows:944503] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55c6ff4c7cc5]
[GlenDows:944503] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.11 sec
----------------------------------------------------------
Test Failed.
"runElastic_Tet10UnitTests" end time: Dec 20 04:13 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runThermoelasticUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

[GlenDows:944510] *** Process received signal ***
[GlenDows:944510] Signal: Floating point exception (8)
[GlenDows:944510] Signal code: Invalid floating point operation (7)
[GlenDows:944510] Failing at address: 0x7f0fcfabdc48
[GlenDows:944510] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0fd4b89520]
[GlenDows:944510] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f0fcfabdc48]
[GlenDows:944510] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0fcfa3d88a]
[GlenDows:944510] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0fcfadde53]
[GlenDows:944510] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0fcf7d5ab3]
[GlenDows:944510] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0fcf892c15]
[GlenDows:944510] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0fcfca1303]
[GlenDows:944510] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0fcfcaa879]
[GlenDows:944510] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0fcfc4b628]
[GlenDows:944510] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f0fcfc4ec14]
[GlenDows:944510] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0fcfc4ee99]
[GlenDows:944510] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0fd3042cf3]
[GlenDows:944510] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0fd4b2b64f]
[GlenDows:944510] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f0fd4b3a895]
[GlenDows:944510] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f0fde2ec53d]
[GlenDows:944510] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x7a)[0x5600db256c2a]
[GlenDows:944510] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0fd54b9ceb]
[GlenDows:944510] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0fd54bfc63]
[GlenDows:944510] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f0fd54c1b03]
[GlenDows:944510] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0fd54c26e7]
[GlenDows:944510] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5600db25395f]
[GlenDows:944510] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0fd4b70d90]
[GlenDows:944510] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0fd4b70e40]
[GlenDows:944510] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5600db253a55]
[GlenDows:944510] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runThermoelasticUnitTests" end time: Dec 20 04:13 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runAugLagStressUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (7.78e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.32e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.12e-05 sec)
[GlenDows:944517] *** Process received signal ***
[GlenDows:944517] Signal: Floating point exception (8)
[GlenDows:944517] Signal code: Invalid floating point operation (7)
[GlenDows:944517] Failing at address: 0x7ff60970ac48
[GlenDows:944517] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff60f98a520]
[GlenDows:944517] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff60970ac48]
[GlenDows:944517] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff60968a88a]
[GlenDows:944517] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff60972ae53]
[GlenDows:944517] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff609422ab3]
[GlenDows:944517] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff6094dfc15]
[GlenDows:944517] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff6098ee303]
[GlenDows:944517] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff6098f7879]
[GlenDows:944517] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff609898628]
[GlenDows:944517] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff60989bc14]
[GlenDows:944517] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff60989be99]
[GlenDows:944517] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff60de43cf3]
[GlenDows:944517] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff60f92c64f]
[GlenDows:944517] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff60f93b895]
[GlenDows:944517] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7ff6196ebd82]
[GlenDows:944517] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff6196ec255]
[GlenDows:944517] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55deb4cfff88]
[GlenDows:944517] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff6102baceb]
[GlenDows:944517] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff6102c0c63]
[GlenDows:944517] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff6102c2b03]
[GlenDows:944517] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff6102c36e7]
[GlenDows:944517] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55deb4cf674f]
[GlenDows:944517] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff60f971d90]
[GlenDows:944517] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff60f971e40]
[GlenDows:944517] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55deb4cf6845]
[GlenDows:944517] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressUnitTests" end time: Dec 20 04:13 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectrostaticsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runElectrostaticsUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

[GlenDows:944524] *** Process received signal ***
[GlenDows:944524] Signal: Floating point exception (8)
[GlenDows:944524] Signal code: Invalid floating point operation (7)
[GlenDows:944524] Failing at address: 0x7f7c852f1c48
[GlenDows:944524] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7c8a3bd520]
[GlenDows:944524] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f7c852f1c48]
[GlenDows:944524] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7c8527188a]
[GlenDows:944524] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7c85311e53]
[GlenDows:944524] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7c85009ab3]
[GlenDows:944524] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7c850c6c15]
[GlenDows:944524] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7c854d5303]
[GlenDows:944524] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7c854de879]
[GlenDows:944524] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7c8547f628]
[GlenDows:944524] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f7c85482c14]
[GlenDows:944524] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7c85482e99]
[GlenDows:944524] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7c88876cf3]
[GlenDows:944524] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7c8a35f64f]
[GlenDows:944524] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f7c8a36e895]
[GlenDows:944524] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f7c93b22d82]
[GlenDows:944524] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7c93b23255]
[GlenDows:944524] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559aed047798]
[GlenDows:944524] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7c8acedceb]
[GlenDows:944524] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7c8acf3c63]
[GlenDows:944524] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f7c8acf5b03]
[GlenDows:944524] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7c8acf66e7]
[GlenDows:944524] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x559aed042a6f]
[GlenDows:944524] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7c8a3a4d90]
[GlenDows:944524] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7c8a3a4e40]
[GlenDows:944524] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x559aed042b65]
[GlenDows:944524] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runElectrostaticsUnitTests" end time: Dec 20 04:13 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runElectroelasticUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9e-07)

Running unit tests ...

[GlenDows:944531] *** Process received signal ***
[GlenDows:944531] Signal: Floating point exception (8)
[GlenDows:944531] Signal code: Invalid floating point operation (7)
[GlenDows:944531] Failing at address: 0x7f53cc9a6c48
[GlenDows:944531] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f53d1a72520]
[GlenDows:944531] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f53cc9a6c48]
[GlenDows:944531] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f53cc92688a]
[GlenDows:944531] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f53cc9c6e53]
[GlenDows:944531] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f53cc6beab3]
[GlenDows:944531] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f53cc77bc15]
[GlenDows:944531] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f53ccb8a303]
[GlenDows:944531] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f53ccb93879]
[GlenDows:944531] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f53ccb34628]
[GlenDows:944531] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f53ccb37c14]
[GlenDows:944531] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f53ccb37e99]
[GlenDows:944531] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f53cff2bcf3]
[GlenDows:944531] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f53d1a1464f]
[GlenDows:944531] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f53d1a23895]
[GlenDows:944531] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f53db1d7d82]
[GlenDows:944531] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f53db1d8255]
[GlenDows:944531] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55ac04ce2ea3]
[GlenDows:944531] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f53d23a2ceb]
[GlenDows:944531] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f53d23a8c63]
[GlenDows:944531] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f53d23aab03]
[GlenDows:944531] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f53d23ab6e7]
[GlenDows:944531] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55ac04ce0f2f]
[GlenDows:944531] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f53d1a59d90]
[GlenDows:944531] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f53d1a59e40]
[GlenDows:944531] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55ac04ce1025]
[GlenDows:944531] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.11 sec
----------------------------------------------------------
Test Failed.
"runElectroelasticUnitTests" end time: Dec 20 04:13 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolutionFunctionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.2e-06)

Running unit tests ...

[GlenDows:944538] *** Process received signal ***
[GlenDows:944538] Signal: Floating point exception (8)
[GlenDows:944538] Signal code: Invalid floating point operation (7)
[GlenDows:944538] Failing at address: 0x7f9243768c48
[GlenDows:944538] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9248834520]
[GlenDows:944538] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f9243768c48]
[GlenDows:944538] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f92436e888a]
[GlenDows:944538] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9243788e53]
[GlenDows:944538] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9243480ab3]
[GlenDows:944538] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f924353dc15]
[GlenDows:944538] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f924394c303]
[GlenDows:944538] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9243955879]
[GlenDows:944538] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f92438f6628]
[GlenDows:944538] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f92438f9c14]
[GlenDows:944538] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f92438f9e99]
[GlenDows:944538] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9246cedcf3]
[GlenDows:944538] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f92487d664f]
[GlenDows:944538] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f92487e5895]
[GlenDows:944538] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f9251f9753d]
[GlenDows:944538] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55fa9d5a2562]
[GlenDows:944538] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9249164ceb]
[GlenDows:944538] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f924916ac63]
[GlenDows:944538] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f924916cb03]
[GlenDows:944538] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f924916d6e7]
[GlenDows:944538] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55fa9d5a084f]
[GlenDows:944538] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f924881bd90]
[GlenDows:944538] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f924881be40]
[GlenDows:944538] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55fa9d5a0945]
[GlenDows:944538] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.13 sec
----------------------------------------------------------
Test Failed.
"runSolutionFunctionUnitTests" end time: Dec 20 04:13 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolverInterfaceUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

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
             time for copying A into supernodes:                0.001400 s
             time for numeric factorization:                    0.000197 s
             total time spent:                                  0.001597 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000050 s

TachoSolver: Release
====================
[Passed] (0.0024 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000208 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000011 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.000377 sec)
[GlenDows:944545] *** Process received signal ***
[GlenDows:944545] Signal: Floating point exception (8)
[GlenDows:944545] Signal code: Invalid floating point operation (7)
[GlenDows:944545] Failing at address: 0x7fafecb45c48
[GlenDows:944545] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7faff2789520]
[GlenDows:944545] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fafecb45c48]
[GlenDows:944545] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fafecac588a]
[GlenDows:944545] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fafecb65e53]
[GlenDows:944545] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fafec85dab3]
[GlenDows:944545] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fafec91ac15]
[GlenDows:944545] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fafecd29303]
[GlenDows:944545] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fafecd32879]
[GlenDows:944545] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fafeccd3628]
[GlenDows:944545] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fafeccd6c14]
[GlenDows:944545] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7fafeccd6e99]
[GlenDows:944545] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7faff0c42cf3]
[GlenDows:944545] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7faff272b64f]
[GlenDows:944545] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7faff273a895]
[GlenDows:944545] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7faffcb33d82]
[GlenDows:944545] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faffcb34255]
[GlenDows:944545] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x564d12153a56]
[GlenDows:944545] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7faff30b9ceb]
[GlenDows:944545] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7faff30bfc63]
[GlenDows:944545] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7faff30c1b03]
[GlenDows:944545] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7faff30c26e7]
[GlenDows:944545] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x564d12145fef]
[GlenDows:944545] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7faff2770d90]
[GlenDows:944545] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7faff2770e40]
[GlenDows:944545] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x564d121460e5]
[GlenDows:944545] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.15 sec
----------------------------------------------------------
Test Failed.
"runSolverInterfaceUnitTests" end time: Dec 20 04:13 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.5e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.00031 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000106 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000219 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.87e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (3.7e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (3.26e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (3.2e-05 sec)
[GlenDows:944552] *** Process received signal ***
[GlenDows:944552] Signal: Floating point exception (8)
[GlenDows:944552] Signal code: Invalid floating point operation (7)
[GlenDows:944552] Failing at address: 0x7fa69a2cec48
[GlenDows:944552] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa6a054e520]
[GlenDows:944552] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fa69a2cec48]
[GlenDows:944552] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa69a24e88a]
[GlenDows:944552] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa69a2eee53]
[GlenDows:944552] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa699fe6ab3]
[GlenDows:944552] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa69a0a3c15]
[GlenDows:944552] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa69a4b2303]
[GlenDows:944552] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa69a4bb879]
[GlenDows:944552] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa69a45c628]
[GlenDows:944552] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fa69a45fc14]
[GlenDows:944552] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa69a45fe99]
[GlenDows:944552] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa69ea07cf3]
[GlenDows:944552] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa6a04f064f]
[GlenDows:944552] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fa6a04ff895]
[GlenDows:944552] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fa6aa2afd82]
[GlenDows:944552] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa6aa2b0255]
[GlenDows:944552] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5630b377caf8]
[GlenDows:944552] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa6a0e7eceb]
[GlenDows:944552] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa6a0e84c63]
[GlenDows:944552] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fa6a0e86b03]
[GlenDows:944552] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa6a0e876e7]
[GlenDows:944552] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x5630b3773e0f]
[GlenDows:944552] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa6a0535d90]
[GlenDows:944552] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa6a0535e40]
[GlenDows:944552] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x5630b3773f05]
[GlenDows:944552] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.15 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressCriterionUnitTests" end time: Dec 20 04:13 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/MultipointConstraintUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

[GlenDows:944559] *** Process received signal ***
[GlenDows:944559] Signal: Floating point exception (8)
[GlenDows:944559] Signal code: Invalid floating point operation (7)
[GlenDows:944559] Failing at address: 0x7fe5f0a9fc48
[GlenDows:944559] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe5f6c90520]
[GlenDows:944559] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fe5f0a9fc48]
[GlenDows:944559] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe5f0a1f88a]
[GlenDows:944559] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe5f0abfe53]
[GlenDows:944559] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe5f07b7ab3]
[GlenDows:944559] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe5f0874c15]
[GlenDows:944559] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe5f0c83303]
[GlenDows:944559] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe5f0c8c879]
[GlenDows:944559] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe5f0c2d628]
[GlenDows:944559] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fe5f0c30c14]
[GlenDows:944559] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe5f0c30e99]
[GlenDows:944559] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe5f5149cf3]
[GlenDows:944559] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe5f6c3264f]
[GlenDows:944559] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fe5f6c41895]
[GlenDows:944559] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fe600a80d82]
[GlenDows:944559] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe600a81255]
[GlenDows:944559] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55fb645eb8d5]
[GlenDows:944559] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe5f75c0ceb]
[GlenDows:944559] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe5f75c6c63]
[GlenDows:944559] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fe5f75c8b03]
[GlenDows:944559] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe5f75c96e7]
[GlenDows:944559] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55fb645e7daf]
[GlenDows:944559] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe5f6c77d90]
[GlenDows:944559] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe5f6c77e40]
[GlenDows:944559] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55fb645e7ea5]
[GlenDows:944559] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.14 sec
----------------------------------------------------------
Test Failed.
"runMultipointConstraintUnitTests" end time: Dec 20 04:13 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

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
             time for copying A into supernodes:                0.009521 s
             time for numeric factorization:                    0.000077 s
             total time spent:                                  0.009598 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000050 s
             total time spent:                                  0.000056 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000014 s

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
[Passed] (0.0173 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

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
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00504 sec)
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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.791043e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.389128e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.263299e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.503171e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.414334e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.453878e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.582146e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.750037e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.476866e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.440481e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.233912e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.334933e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.161781e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.485107e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.791145e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.321787e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.625812e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.593980e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.445433e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.416178e-13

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.601997e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.447367e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.669120e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.499559e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770520e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.67350594e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     1.72128978e-12
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.44506629e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     9.03543906e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     1.27151800e-09
1.00000000e-06     8.76490047e+00     8.76490047e+00     3.99526634e-09
TachoSolver: Release
====================
[Passed] (0.0229 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.0049 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000016 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000013 s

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
[Passed] (0.00469 sec)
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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.472785e-12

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.363718e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.522592e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.861990e-12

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.365730e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.689674e-12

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.342701e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.325497e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.368528e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.377097e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.322539e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.860810e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.635734e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.653943e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.192702e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.226546e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.762207e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.504779e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.981563e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468886e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.027662e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.064071e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.323833e-12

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.663908e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.706126e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     8.12683254e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     6.67021993e-13
1.00000000e-03     2.24863477e+00     2.24863477e+00     9.96136507e-12
1.00000000e-04     2.24863477e+00     2.24863477e+00     1.01505027e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     9.53946699e-10
1.00000000e-06     2.24863477e+00     2.24863480e+00     2.90943998e-08
TachoSolver: Release
====================
[Passed] (0.0237 sec)

Total Time: 0.0789 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 20 04:13 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (4.95e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.24e-05 sec)
[GlenDows:944573] *** Process received signal ***
[GlenDows:944573] Signal: Floating point exception (8)
[GlenDows:944573] Signal code: Invalid floating point operation (7)
[GlenDows:944573] Failing at address: 0x7f579c8e2c48
[GlenDows:944573] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f57a19ae520]
[GlenDows:944573] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f579c8e2c48]
[GlenDows:944573] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f579c86288a]
[GlenDows:944573] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f579c902e53]
[GlenDows:944573] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f579c5faab3]
[GlenDows:944573] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f579c6b7c15]
[GlenDows:944573] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f579cac6303]
[GlenDows:944573] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f579cacf879]
[GlenDows:944573] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f579ca70628]
[GlenDows:944573] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f579ca73c14]
[GlenDows:944573] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f579ca73e99]
[GlenDows:944573] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f579fe67cf3]
[GlenDows:944573] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f57a195064f]
[GlenDows:944573] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f57a195f895]
[GlenDows:944573] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f57ab113d82]
[GlenDows:944573] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f57ab114255]
[GlenDows:944573] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55f27525959b]
[GlenDows:944573] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f57a22deceb]
[GlenDows:944573] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f57a22e4c63]
[GlenDows:944573] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f57a22e6b03]
[GlenDows:944573] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f57a22e76e7]
[GlenDows:944573] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55f27524934f]
[GlenDows:944573] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f57a1995d90]
[GlenDows:944573] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f57a1995e40]
[GlenDows:944573] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55f275249445]
[GlenDows:944573] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runElastostaticTotalLagrangianUnitTests" end time: Dec 20 04:13 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

[GlenDows:944580] *** Process received signal ***
[GlenDows:944580] Signal: Floating point exception (8)
[GlenDows:944580] Signal code: Invalid floating point operation (7)
[GlenDows:944580] Failing at address: 0x7f5f81dbcc48
[GlenDows:944580] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5f86e88520]
[GlenDows:944580] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f5f81dbcc48]
[GlenDows:944580] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5f81d3c88a]
[GlenDows:944580] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5f81ddce53]
[GlenDows:944580] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5f81ad4ab3]
[GlenDows:944580] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5f81b91c15]
[GlenDows:944580] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5f81fa0303]
[GlenDows:944580] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5f81fa9879]
[GlenDows:944580] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5f81f4a628]
[GlenDows:944580] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f5f81f4dc14]
[GlenDows:944580] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5f81f4de99]
[GlenDows:944580] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5f85341cf3]
[GlenDows:944580] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5f86e2a64f]
[GlenDows:944580] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f5f86e39895]
[GlenDows:944580] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f5f905edd82]
[GlenDows:944580] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5f905ee255]
[GlenDows:944580] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55e9eddedca8]
[GlenDows:944580] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5f877b8ceb]
[GlenDows:944580] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5f877bec63]
[GlenDows:944580] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f5f877c0b03]
[GlenDows:944580] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5f877c16e7]
[GlenDows:944580] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e9eddd0c4f]
[GlenDows:944580] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5f86e6fd90]
[GlenDows:944580] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5f86e6fe40]
[GlenDows:944580] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e9eddd0d45]
[GlenDows:944580] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 20 04:13 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/HelmholtzFilterUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[GlenDows:944587] *** Process received signal ***
[GlenDows:944587] Signal: Floating point exception (8)
[GlenDows:944587] Signal code: Invalid floating point operation (7)
[GlenDows:944587] Failing at address: 0x7fd8e0b9fc48
[GlenDows:944587] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd8e6e1f520]
[GlenDows:944587] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fd8e0b9fc48]
[GlenDows:944587] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd8e0b1f88a]
[GlenDows:944587] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd8e0bbfe53]
[GlenDows:944587] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd8e08b7ab3]
[GlenDows:944587] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-bx2ottv56cu36b6nzwkawan64glypzae/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd8e0974c15]
[GlenDows:944587] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd8e0d83303]
[GlenDows:944587] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd8e0d8c879]
[GlenDows:944587] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd8e0d2d628]
[GlenDows:944587] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fd8e0d30c14]
[GlenDows:944587] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-svletm64tfw5n2afbyyixiuvsmgslb6u/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd8e0d30e99]
[GlenDows:944587] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd8e52d8cf3]
[GlenDows:944587] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd8e6dc164f]
[GlenDows:944587] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fd8e6dd0895]
[GlenDows:944587] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fd8f0b80d82]
[GlenDows:944587] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd8f0b81255]
[GlenDows:944587] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55c56bf0a5c3]
[GlenDows:944587] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd8e774fceb]
[GlenDows:944587] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd8e7755c63]
[GlenDows:944587] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fd8e7757b03]
[GlenDows:944587] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-yl2xvfv6vp4lqz3qltz3iaaepb3r2u6e/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd8e77586e7]
[GlenDows:944587] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55c56bf01bef]
[GlenDows:944587] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd8e6e06d90]
[GlenDows:944587] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd8e6e06e40]
[GlenDows:944587] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55c56bf01ce5]
[GlenDows:944587] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.12 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Dec 20 04:13 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/TachoSolverUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runTachoSolverUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 4.1e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 5.7e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000215 s
             total time spent:                                  0.000231 s

ExternalInterface:: factorize time 0.0002837
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000034 s
             time for numeric solve:                            0.000072 s
             total time spent:                                  0.000107 s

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
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000022 s
             total time spent:                                  0.000023 s

tacho:: solve time (10) = 0.0007098
tacho:: relative error = 7.00135e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000007 s

results after refactoring (numeric only) matrix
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
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000025 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.0008116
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

ExternalInterface:: analyze time 2.63e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000003 s
             time for numeric factorization:                    0.000162 s
             total time spent:                                  0.000165 s

ExternalInterface:: factorize time 0.0002112
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.0005694
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000010 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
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
             time for numeric solve:                            0.000002 s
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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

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

tacho:: solve time (10) = 0.0004811
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00373 sec)

Total Time: 0.00391 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 20 04:13 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-fspqxv4qm345hfoztu7aortpwsibh5xe/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/MeshMapUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests
"runMeshMapUnitTests" start time: Dec 20 04:13 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.2e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0107 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00801 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00312 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00168 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00656 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.95e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.16e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00417 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00413 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00396 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /home/hansen/Codes/Morphorm/analyze/src/Plato_MeshMap.hpp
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
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00178 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00457 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00419 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /home/hansen/Codes/Morphorm/analyze/src/Plato_MeshMap.hpp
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
 [FAILED]  (0.00201 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00437 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.227 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.64 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.93 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[50708,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  11.10 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 20 04:14 MST
"runMeshMapUnitTests" time elapsed: 00:00:11
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-lp3pfm2/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 20 04:14 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (8e-06 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (6e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (6e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (1e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (1e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (5e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (2e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (1e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (6e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (5.3e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (1.6e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (1.2e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (2e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (1.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (9e-06 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (2.2e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1e-05 sec)

Total Time: 0.000325 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 20 04:14 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 20 04:14 MST
