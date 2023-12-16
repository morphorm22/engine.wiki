Start testing: Dec 16 04:15 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoMathHelpersUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 16 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

[GlenDows:138191] *** Process received signal ***
[GlenDows:138191] Signal: Floating point exception (8)
[GlenDows:138191] Signal code: Invalid floating point operation (7)
[GlenDows:138191] Failing at address: 0x7ffb47be7c48
[GlenDows:138191] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffb4ccb3520]
[GlenDows:138191] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ffb47be7c48]
[GlenDows:138191] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffb47b6788a]
[GlenDows:138191] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffb47c07e53]
[GlenDows:138191] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffb478ffab3]
[GlenDows:138191] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffb479bcc15]
[GlenDows:138191] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffb47dcb303]
[GlenDows:138191] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffb47dd4879]
[GlenDows:138191] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffb47d75628]
[GlenDows:138191] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ffb47d78c14]
[GlenDows:138191] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffb47d78e99]
[GlenDows:138191] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffb4b16ccf3]
[GlenDows:138191] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffb4cc5564f]
[GlenDows:138191] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ffb4cc64895]
[GlenDows:138191] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7ffb56418d82]
[GlenDows:138191] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffb56419255]
[GlenDows:138191] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoMathHelpersUnitTests(+0x68f6f)[0x55d7af3caf6f]
[GlenDows:138191] [17] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55d7af3cc78d]
[GlenDows:138191] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffb4d5e3ceb]
[GlenDows:138191] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffb4d5e9c63]
[GlenDows:138191] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ffb4d5ebb03]
[GlenDows:138191] [21] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffb4d5ec6e7]
[GlenDows:138191] [22] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55d7af3a2b8f]
[GlenDows:138191] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffb4cc9ad90]
[GlenDows:138191] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffb4cc9ae40]
[GlenDows:138191] [25] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55d7af3a2c85]
[GlenDows:138191] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 16 04:16 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BLASUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runBLASUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (9.03e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (0.000856 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000111 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.7e-06 sec)
[GlenDows:138198] *** Process received signal ***
[GlenDows:138198] Signal: Floating point exception (8)
[GlenDows:138198] Signal code: Invalid floating point operation (7)
[GlenDows:138198] Failing at address: 0x7f65dd0a6c48
[GlenDows:138198] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f65ec54b520]
[GlenDows:138198] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f65dd0a6c48]
[GlenDows:138198] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f65dd02688a]
[GlenDows:138198] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f65dd0c6e53]
[GlenDows:138198] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f65dcdbeab3]
[GlenDows:138198] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f65dce7bc15]
[GlenDows:138198] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f65dd28a303]
[GlenDows:138198] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f65dd293879]
[GlenDows:138198] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f65dd234628]
[GlenDows:138198] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f65dd237c14]
[GlenDows:138198] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f65dd237e99]
[GlenDows:138198] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f65e07d5cf3]
[GlenDows:138198] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f65e3d0464f]
[GlenDows:138198] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f65e3d13895]
[GlenDows:138198] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f65ed4a9d82]
[GlenDows:138198] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f65ed4aa255]
[GlenDows:138198] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x562c730e5c98]
[GlenDows:138198] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f65ece7bceb]
[GlenDows:138198] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f65ece81c63]
[GlenDows:138198] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f65ece83b03]
[GlenDows:138198] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f65ece846e7]
[GlenDows:138198] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BLASUnitTests(main+0x4f)[0x562c730e39af]
[GlenDows:138198] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f65ec532d90]
[GlenDows:138198] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f65ec532e40]
[GlenDows:138198] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BLASUnitTests(_start+0x25)[0x562c730e3aa5]
[GlenDows:138198] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 16 04:16 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroThermalUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runElectroThermalUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

[GlenDows:138205] *** Process received signal ***
[GlenDows:138205] Signal: Floating point exception (8)
[GlenDows:138205] Signal code: Invalid floating point operation (7)
[GlenDows:138205] Failing at address: 0x7fbbabdc0c48
[GlenDows:138205] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbbb0e8c520]
[GlenDows:138205] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fbbabdc0c48]
[GlenDows:138205] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbbabd4088a]
[GlenDows:138205] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbbabde0e53]
[GlenDows:138205] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbbabad8ab3]
[GlenDows:138205] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbbabb95c15]
[GlenDows:138205] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbbabfa4303]
[GlenDows:138205] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbbabfad879]
[GlenDows:138205] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbbabf4e628]
[GlenDows:138205] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fbbabf51c14]
[GlenDows:138205] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbbabf51e99]
[GlenDows:138205] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbbaf345cf3]
[GlenDows:138205] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbbb0e2e64f]
[GlenDows:138205] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fbbb0e3d895]
[GlenDows:138205] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fbbba5f1d82]
[GlenDows:138205] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbbba5f2255]
[GlenDows:138205] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55df701026f2]
[GlenDows:138205] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbbb17bcceb]
[GlenDows:138205] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbbb17c2c63]
[GlenDows:138205] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fbbb17c4b03]
[GlenDows:138205] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbbb17c56e7]
[GlenDows:138205] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55df7010043f]
[GlenDows:138205] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbbb0e73d90]
[GlenDows:138205] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbbb0e73e40]
[GlenDows:138205] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55df70100535]
[GlenDows:138205] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 16 04:16 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/EllipticNitscheUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.00027 sec)
[GlenDows:138212] *** Process received signal ***
[GlenDows:138212] Signal: Floating point exception (8)
[GlenDows:138212] Signal code: Invalid floating point operation (7)
[GlenDows:138212] Failing at address: 0x7f13be0b0c48
[GlenDows:138212] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f13c317c520]
[GlenDows:138212] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f13be0b0c48]
[GlenDows:138212] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f13be03088a]
[GlenDows:138212] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f13be0d0e53]
[GlenDows:138212] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f13bddc8ab3]
[GlenDows:138212] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f13bde85c15]
[GlenDows:138212] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f13be294303]
[GlenDows:138212] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f13be29d879]
[GlenDows:138212] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f13be23e628]
[GlenDows:138212] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f13be241c14]
[GlenDows:138212] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f13be241e99]
[GlenDows:138212] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f13c1635cf3]
[GlenDows:138212] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f13c311e64f]
[GlenDows:138212] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f13c312d895]
[GlenDows:138212] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f13cc8e1d82]
[GlenDows:138212] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f13cc8e2255]
[GlenDows:138212] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5652ca517d2e]
[GlenDows:138212] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f13c3aacceb]
[GlenDows:138212] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f13c3ab2c63]
[GlenDows:138212] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f13c3ab4b03]
[GlenDows:138212] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f13c3ab56e7]
[GlenDows:138212] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5652ca51396f]
[GlenDows:138212] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f13c3163d90]
[GlenDows:138212] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f13c3163e40]
[GlenDows:138212] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5652ca513a65]
[GlenDows:138212] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 16 04:16 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/LinearMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.2e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000135 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000123 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.69e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.15e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.24e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.6e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.14e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.81e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.54e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5.02e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (9.06e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000126 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (0.000114 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.95e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.76e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.64e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.94e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (8.93e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.32e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.57e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (0.000107 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.49e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (0.000126 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.45e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (0.000105 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.45e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (9.75e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.47e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (0.000107 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.44e-05 sec)

Total Time: 0.00316 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 16 04:16 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000166 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (3.06e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.00015 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000908 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000101 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000919 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (9.09e-05 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000233 sec)

Total Time: 0.00298 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 16 04:16 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/MaterialBasisUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runMaterialBasisUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.5e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000268 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000103 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (7.74e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (8.35e-05 sec)

Total Time: 0.000696 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 16 04:16 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ReadDataUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runReadDataUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (4.7e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.1e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.16e-05 sec)
[GlenDows:138240] *** Process received signal ***
[GlenDows:138240] Signal: Floating point exception (8)
[GlenDows:138240] Signal code: Invalid floating point operation (7)
[GlenDows:138240] Failing at address: 0x7f6cc0569c48
[GlenDows:138240] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6cc575b520]
[GlenDows:138240] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f6cc0569c48]
[GlenDows:138240] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6cc04e988a]
[GlenDows:138240] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6cc0589e53]
[GlenDows:138240] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6cc0281ab3]
[GlenDows:138240] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6cc033ec15]
[GlenDows:138240] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6cc074d303]
[GlenDows:138240] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6cc0756879]
[GlenDows:138240] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6cc06f7628]
[GlenDows:138240] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f6cc06fac14]
[GlenDows:138240] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6cc06fae99]
[GlenDows:138240] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6cc3c14cf3]
[GlenDows:138240] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6cc56fd64f]
[GlenDows:138240] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f6cc570c895]
[GlenDows:138240] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f6cced9ad82]
[GlenDows:138240] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6cced9b255]
[GlenDows:138240] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55bcbaa9fa57]
[GlenDows:138240] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6cc608bceb]
[GlenDows:138240] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6cc6091c63]
[GlenDows:138240] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f6cc6093b03]
[GlenDows:138240] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6cc60946e7]
[GlenDows:138240] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ReadDataUnitTests(main+0x4f)[0x55bcbaa9b57f]
[GlenDows:138240] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6cc5742d90]
[GlenDows:138240] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6cc5742e40]
[GlenDows:138240] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ReadDataUnitTests(_start+0x25)[0x55bcbaa9b675]
[GlenDows:138240] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 16 04:16 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoSpatialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

[GlenDows:138247] *** Process received signal ***
[GlenDows:138247] Signal: Floating point exception (8)
[GlenDows:138247] Signal code: Invalid floating point operation (7)
[GlenDows:138247] Failing at address: 0x7f5737710c48
[GlenDows:138247] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f573c7dc520]
[GlenDows:138247] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f5737710c48]
[GlenDows:138247] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f573769088a]
[GlenDows:138247] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5737730e53]
[GlenDows:138247] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5737428ab3]
[GlenDows:138247] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f57374e5c15]
[GlenDows:138247] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f57378f4303]
[GlenDows:138247] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f57378fd879]
[GlenDows:138247] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f573789e628]
[GlenDows:138247] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f57378a1c14]
[GlenDows:138247] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f57378a1e99]
[GlenDows:138247] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f573ac95cf3]
[GlenDows:138247] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f573c77e64f]
[GlenDows:138247] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f573c78d895]
[GlenDows:138247] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f5745f41d82]
[GlenDows:138247] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5745f42255]
[GlenDows:138247] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x559706adbb22]
[GlenDows:138247] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f573d10cceb]
[GlenDows:138247] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f573d112c63]
[GlenDows:138247] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f573d114b03]
[GlenDows:138247] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f573d1156e7]
[GlenDows:138247] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x559706ad93bf]
[GlenDows:138247] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f573c7c3d90]
[GlenDows:138247] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f573c7c3e40]
[GlenDows:138247] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x559706ad94b5]
[GlenDows:138247] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 16 04:16 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElementUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runElementUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.16e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.3e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.7e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.34e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.14e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.5e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (9e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.21e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.3e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.5e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.4e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.17e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.9e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000161 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.0002 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2.1e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.6e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.82e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.6e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.5e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000159 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (6.89e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.24e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.6e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.5e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.5e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.4e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.2e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.04e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.2e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (9.6e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.5e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.93e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (3.91e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.4e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.11e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.7e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.4e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.2e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.27e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (5.7e-05 sec)
[GlenDows:138254] *** Process received signal ***
[GlenDows:138254] Signal: Floating point exception (8)
[GlenDows:138254] Signal code: Invalid floating point operation (7)
[GlenDows:138254] Failing at address: 0x7f12422b2c48
[GlenDows:138254] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1250481520]
[GlenDows:138254] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f12422b2c48]
[GlenDows:138254] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f124223288a]
[GlenDows:138254] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12422d2e53]
[GlenDows:138254] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1241fcaab3]
[GlenDows:138254] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1242087c15]
[GlenDows:138254] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1242496303]
[GlenDows:138254] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f124249f879]
[GlenDows:138254] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1242440628]
[GlenDows:138254] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f1242443c14]
[GlenDows:138254] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1242443e99]
[GlenDows:138254] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f12459cecf3]
[GlenDows:138254] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1247c3a64f]
[GlenDows:138254] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f1247c49895]
[GlenDows:138254] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f1250f09d82]
[GlenDows:138254] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1250f0a255]
[GlenDows:138254] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557b4aa0c348]
[GlenDows:138254] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1250db1ceb]
[GlenDows:138254] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1250db7c63]
[GlenDows:138254] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f1250db9b03]
[GlenDows:138254] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1250dba6e7]
[GlenDows:138254] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElementUnitTests(main+0x4f)[0x557b4a9e1e6f]
[GlenDows:138254] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1250468d90]
[GlenDows:138254] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1250468e40]
[GlenDows:138254] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElementUnitTests(_start+0x25)[0x557b4a9e1f65]
[GlenDows:138254] *** End of error message ***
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
"runElementUnitTests" end time: Dec 16 04:16 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/PlatoMathTypesUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000246 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.28e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (2.24e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (7.1e-06 sec)

Total Time: 0.000576 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.10 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 16 04:16 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/TensorNormUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runTensorNormUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000174 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (7.53e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.55e-05 sec)

Total Time: 0.000498 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 16 04:16 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.4e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.6e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.6e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.5e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.1e-06 sec)

Total Time: 0.000227 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.15 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 16 04:16 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runThermostaticUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000153 sec)
[GlenDows:138282] *** Process received signal ***
[GlenDows:138282] Signal: Floating point exception (8)
[GlenDows:138282] Signal code: Invalid floating point operation (7)
[GlenDows:138282] Failing at address: 0x7f7e89bb1c48
[GlenDows:138282] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7e8ec7d520]
[GlenDows:138282] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f7e89bb1c48]
[GlenDows:138282] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7e89b3188a]
[GlenDows:138282] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7e89bd1e53]
[GlenDows:138282] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7e898c9ab3]
[GlenDows:138282] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7e89986c15]
[GlenDows:138282] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7e89d95303]
[GlenDows:138282] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7e89d9e879]
[GlenDows:138282] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7e89d3f628]
[GlenDows:138282] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f7e89d42c14]
[GlenDows:138282] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7e89d42e99]
[GlenDows:138282] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7e8d136cf3]
[GlenDows:138282] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7e8ec1f64f]
[GlenDows:138282] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f7e8ec2e895]
[GlenDows:138282] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f7e983e2d82]
[GlenDows:138282] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7e983e3255]
[GlenDows:138282] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5639769d08e8]
[GlenDows:138282] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7e8f5adceb]
[GlenDows:138282] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7e8f5b3c63]
[GlenDows:138282] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f7e8f5b5b03]
[GlenDows:138282] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7e8f5b66e7]
[GlenDows:138282] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5639769c02af]
[GlenDows:138282] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7e8ec64d90]
[GlenDows:138282] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7e8ec64e40]
[GlenDows:138282] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5639769c03a5]
[GlenDows:138282] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 16 04:16 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runElastostaticUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

[GlenDows:138289] *** Process received signal ***
[GlenDows:138289] Signal: Floating point exception (8)
[GlenDows:138289] Signal code: Invalid floating point operation (7)
[GlenDows:138289] Failing at address: 0x7ff279787c48
[GlenDows:138289] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff27e853520]
[GlenDows:138289] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff279787c48]
[GlenDows:138289] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff27970788a]
[GlenDows:138289] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff2797a7e53]
[GlenDows:138289] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff27949fab3]
[GlenDows:138289] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff27955cc15]
[GlenDows:138289] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff27996b303]
[GlenDows:138289] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff279974879]
[GlenDows:138289] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff279915628]
[GlenDows:138289] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff279918c14]
[GlenDows:138289] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff279918e99]
[GlenDows:138289] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff27cd0ccf3]
[GlenDows:138289] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff27e7f564f]
[GlenDows:138289] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff27e804895]
[GlenDows:138289] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7ff287fb8d82]
[GlenDows:138289] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff287fb9255]
[GlenDows:138289] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56280ad21483]
[GlenDows:138289] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff27f183ceb]
[GlenDows:138289] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff27f189c63]
[GlenDows:138289] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff27f18bb03]
[GlenDows:138289] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff27f18c6e7]
[GlenDows:138289] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56280ad1130f]
[GlenDows:138289] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff27e83ad90]
[GlenDows:138289] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff27e83ae40]
[GlenDows:138289] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticUnitTests(_start+0x25)[0x56280ad11405]
[GlenDows:138289] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 16 04:16 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/Elastic_Tet10UnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[GlenDows:138296] *** Process received signal ***
[GlenDows:138296] Signal: Floating point exception (8)
[GlenDows:138296] Signal code: Invalid floating point operation (7)
[GlenDows:138296] Failing at address: 0x7f1141bbdc48
[GlenDows:138296] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1146c89520]
[GlenDows:138296] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f1141bbdc48]
[GlenDows:138296] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1141b3d88a]
[GlenDows:138296] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1141bdde53]
[GlenDows:138296] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f11418d5ab3]
[GlenDows:138296] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1141992c15]
[GlenDows:138296] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1141da1303]
[GlenDows:138296] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1141daa879]
[GlenDows:138296] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1141d4b628]
[GlenDows:138296] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f1141d4ec14]
[GlenDows:138296] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1141d4ee99]
[GlenDows:138296] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1145142cf3]
[GlenDows:138296] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1146c2b64f]
[GlenDows:138296] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f1146c3a895]
[GlenDows:138296] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f11503eed82]
[GlenDows:138296] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f11503ef255]
[GlenDows:138296] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x558491a56973]
[GlenDows:138296] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f11475b9ceb]
[GlenDows:138296] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f11475bfc63]
[GlenDows:138296] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f11475c1b03]
[GlenDows:138296] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f11475c26e7]
[GlenDows:138296] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x558491a41bcf]
[GlenDows:138296] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1146c70d90]
[GlenDows:138296] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1146c70e40]
[GlenDows:138296] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x558491a41cc5]
[GlenDows:138296] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 16 04:16 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runThermoelasticUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[GlenDows:138303] *** Process received signal ***
[GlenDows:138303] Signal: Floating point exception (8)
[GlenDows:138303] Signal code: Invalid floating point operation (7)
[GlenDows:138303] Failing at address: 0x7f95cb79ec48
[GlenDows:138303] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f95d086a520]
[GlenDows:138303] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f95cb79ec48]
[GlenDows:138303] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f95cb71e88a]
[GlenDows:138303] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f95cb7bee53]
[GlenDows:138303] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f95cb4b6ab3]
[GlenDows:138303] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f95cb573c15]
[GlenDows:138303] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95cb982303]
[GlenDows:138303] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95cb98b879]
[GlenDows:138303] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f95cb92c628]
[GlenDows:138303] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f95cb92fc14]
[GlenDows:138303] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f95cb92fe99]
[GlenDows:138303] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f95ced23cf3]
[GlenDows:138303] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f95d080c64f]
[GlenDows:138303] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f95d081b895]
[GlenDows:138303] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f95d9fcd53d]
[GlenDows:138303] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x7a)[0x56553b6fbc2a]
[GlenDows:138303] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f95d119aceb]
[GlenDows:138303] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f95d11a0c63]
[GlenDows:138303] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f95d11a2b03]
[GlenDows:138303] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f95d11a36e7]
[GlenDows:138303] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x56553b6f895f]
[GlenDows:138303] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f95d0851d90]
[GlenDows:138303] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f95d0851e40]
[GlenDows:138303] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x56553b6f8a55]
[GlenDows:138303] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 16 04:16 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runAugLagStressUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.77e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (4.35e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.17e-05 sec)
[GlenDows:138310] *** Process received signal ***
[GlenDows:138310] Signal: Floating point exception (8)
[GlenDows:138310] Signal code: Invalid floating point operation (7)
[GlenDows:138310] Failing at address: 0x7fa720d56c48
[GlenDows:138310] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa726fd6520]
[GlenDows:138310] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fa720d56c48]
[GlenDows:138310] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa720cd688a]
[GlenDows:138310] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa720d76e53]
[GlenDows:138310] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa720a6eab3]
[GlenDows:138310] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa720b2bc15]
[GlenDows:138310] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa720f3a303]
[GlenDows:138310] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa720f43879]
[GlenDows:138310] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa720ee4628]
[GlenDows:138310] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fa720ee7c14]
[GlenDows:138310] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa720ee7e99]
[GlenDows:138310] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa72548fcf3]
[GlenDows:138310] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa726f7864f]
[GlenDows:138310] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fa726f87895]
[GlenDows:138310] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fa730d37d82]
[GlenDows:138310] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa730d38255]
[GlenDows:138310] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563379e91f88]
[GlenDows:138310] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa727906ceb]
[GlenDows:138310] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa72790cc63]
[GlenDows:138310] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fa72790eb03]
[GlenDows:138310] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa72790f6e7]
[GlenDows:138310] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressUnitTests(main+0x4f)[0x563379e8874f]
[GlenDows:138310] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa726fbdd90]
[GlenDows:138310] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa726fbde40]
[GlenDows:138310] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressUnitTests(_start+0x25)[0x563379e88845]
[GlenDows:138310] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 16 04:16 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectrostaticsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runElectrostaticsUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

[GlenDows:138317] *** Process received signal ***
[GlenDows:138317] Signal: Floating point exception (8)
[GlenDows:138317] Signal code: Invalid floating point operation (7)
[GlenDows:138317] Failing at address: 0x7f1f5e892c48
[GlenDows:138317] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1f6395e520]
[GlenDows:138317] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f1f5e892c48]
[GlenDows:138317] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1f5e81288a]
[GlenDows:138317] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1f5e8b2e53]
[GlenDows:138317] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1f5e5aaab3]
[GlenDows:138317] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1f5e667c15]
[GlenDows:138317] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1f5ea76303]
[GlenDows:138317] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1f5ea7f879]
[GlenDows:138317] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1f5ea20628]
[GlenDows:138317] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f1f5ea23c14]
[GlenDows:138317] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1f5ea23e99]
[GlenDows:138317] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1f61e17cf3]
[GlenDows:138317] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1f6390064f]
[GlenDows:138317] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f1f6390f895]
[GlenDows:138317] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f1f6d0c3d82]
[GlenDows:138317] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1f6d0c4255]
[GlenDows:138317] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561265613798]
[GlenDows:138317] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1f6428eceb]
[GlenDows:138317] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1f64294c63]
[GlenDows:138317] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f1f64296b03]
[GlenDows:138317] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1f642976e7]
[GlenDows:138317] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56126560ea6f]
[GlenDows:138317] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1f63945d90]
[GlenDows:138317] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1f63945e40]
[GlenDows:138317] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56126560eb65]
[GlenDows:138317] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 16 04:16 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runElectroelasticUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.3e-06)

Running unit tests ...

[GlenDows:138324] *** Process received signal ***
[GlenDows:138324] Signal: Floating point exception (8)
[GlenDows:138324] Signal code: Invalid floating point operation (7)
[GlenDows:138324] Failing at address: 0x7f0a20aa1c48
[GlenDows:138324] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0a25b6d520]
[GlenDows:138324] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f0a20aa1c48]
[GlenDows:138324] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0a20a2188a]
[GlenDows:138324] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0a20ac1e53]
[GlenDows:138324] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0a207b9ab3]
[GlenDows:138324] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0a20876c15]
[GlenDows:138324] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0a20c85303]
[GlenDows:138324] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0a20c8e879]
[GlenDows:138324] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0a20c2f628]
[GlenDows:138324] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f0a20c32c14]
[GlenDows:138324] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0a20c32e99]
[GlenDows:138324] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0a24026cf3]
[GlenDows:138324] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0a25b0f64f]
[GlenDows:138324] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f0a25b1e895]
[GlenDows:138324] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f0a2f2d2d82]
[GlenDows:138324] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0a2f2d3255]
[GlenDows:138324] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x5642b66ceea3]
[GlenDows:138324] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0a2649dceb]
[GlenDows:138324] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0a264a3c63]
[GlenDows:138324] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f0a264a5b03]
[GlenDows:138324] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0a264a66e7]
[GlenDows:138324] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5642b66ccf2f]
[GlenDows:138324] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0a25b54d90]
[GlenDows:138324] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0a25b54e40]
[GlenDows:138324] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5642b66cd025]
[GlenDows:138324] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 16 04:16 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolutionFunctionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

[GlenDows:138331] *** Process received signal ***
[GlenDows:138331] Signal: Floating point exception (8)
[GlenDows:138331] Signal code: Invalid floating point operation (7)
[GlenDows:138331] Failing at address: 0x7f1b38fd3c48
[GlenDows:138331] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1b3e09f520]
[GlenDows:138331] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f1b38fd3c48]
[GlenDows:138331] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1b38f5388a]
[GlenDows:138331] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1b38ff3e53]
[GlenDows:138331] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1b38cebab3]
[GlenDows:138331] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1b38da8c15]
[GlenDows:138331] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1b391b7303]
[GlenDows:138331] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1b391c0879]
[GlenDows:138331] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1b39161628]
[GlenDows:138331] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f1b39164c14]
[GlenDows:138331] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1b39164e99]
[GlenDows:138331] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1b3c558cf3]
[GlenDows:138331] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1b3e04164f]
[GlenDows:138331] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f1b3e050895]
[GlenDows:138331] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f1b4780253d]
[GlenDows:138331] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55a998eac562]
[GlenDows:138331] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1b3e9cfceb]
[GlenDows:138331] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1b3e9d5c63]
[GlenDows:138331] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f1b3e9d7b03]
[GlenDows:138331] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1b3e9d86e7]
[GlenDows:138331] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55a998eaa84f]
[GlenDows:138331] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1b3e086d90]
[GlenDows:138331] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1b3e086e40]
[GlenDows:138331] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55a998eaa945]
[GlenDows:138331] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 16 04:16 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolverInterfaceUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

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
             time for copying A into supernodes:                0.032393 s
             time for numeric factorization:                    0.000191 s
             total time spent:                                  0.032583 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000085 s
             total time spent:                                  0.000091 s

TachoSolver: Release
====================
[Passed] (0.0333 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000222 sec)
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
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000009 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000022 s
             total time spent:                                  0.000024 s

TachoSolver: Release
====================
[Passed] (0.000297 sec)
[GlenDows:138338] *** Process received signal ***
[GlenDows:138338] Signal: Floating point exception (8)
[GlenDows:138338] Signal code: Invalid floating point operation (7)
[GlenDows:138338] Failing at address: 0x7f8bc2129c48
[GlenDows:138338] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8bc7d6d520]
[GlenDows:138338] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f8bc2129c48]
[GlenDows:138338] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8bc20a988a]
[GlenDows:138338] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8bc2149e53]
[GlenDows:138338] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8bc1e41ab3]
[GlenDows:138338] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8bc1efec15]
[GlenDows:138338] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8bc230d303]
[GlenDows:138338] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8bc2316879]
[GlenDows:138338] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8bc22b7628]
[GlenDows:138338] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f8bc22bac14]
[GlenDows:138338] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8bc22bae99]
[GlenDows:138338] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8bc6226cf3]
[GlenDows:138338] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8bc7d0f64f]
[GlenDows:138338] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f8bc7d1e895]
[GlenDows:138338] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f8bd2117d82]
[GlenDows:138338] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8bd2118255]
[GlenDows:138338] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x564b974a5a56]
[GlenDows:138338] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8bc869dceb]
[GlenDows:138338] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8bc86a3c63]
[GlenDows:138338] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f8bc86a5b03]
[GlenDows:138338] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8bc86a66e7]
[GlenDows:138338] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x564b97497fef]
[GlenDows:138338] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8bc7d54d90]
[GlenDows:138338] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8bc7d54e40]
[GlenDows:138338] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x564b974980e5]
[GlenDows:138338] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.18 sec
----------------------------------------------------------
Test Failed.
"runSolverInterfaceUnitTests" end time: Dec 16 04:16 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000282 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000129 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000183 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.65e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (4.81e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (4.38e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.9e-05 sec)
[GlenDows:138345] *** Process received signal ***
[GlenDows:138345] Signal: Floating point exception (8)
[GlenDows:138345] Signal code: Invalid floating point operation (7)
[GlenDows:138345] Failing at address: 0x7fb600069c48
[GlenDows:138345] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb6062e9520]
[GlenDows:138345] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fb600069c48]
[GlenDows:138345] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb5fffe988a]
[GlenDows:138345] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb600089e53]
[GlenDows:138345] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb5ffd81ab3]
[GlenDows:138345] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb5ffe3ec15]
[GlenDows:138345] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb60024d303]
[GlenDows:138345] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb600256879]
[GlenDows:138345] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb6001f7628]
[GlenDows:138345] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fb6001fac14]
[GlenDows:138345] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb6001fae99]
[GlenDows:138345] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb6047a2cf3]
[GlenDows:138345] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb60628b64f]
[GlenDows:138345] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fb60629a895]
[GlenDows:138345] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fb61004ad82]
[GlenDows:138345] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb61004b255]
[GlenDows:138345] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b9e3735af8]
[GlenDows:138345] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb606c19ceb]
[GlenDows:138345] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb606c1fc63]
[GlenDows:138345] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fb606c21b03]
[GlenDows:138345] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb606c226e7]
[GlenDows:138345] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55b9e372ce0f]
[GlenDows:138345] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb6062d0d90]
[GlenDows:138345] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb6062d0e40]
[GlenDows:138345] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55b9e372cf05]
[GlenDows:138345] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 16 04:16 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/MultipointConstraintUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

[GlenDows:138352] *** Process received signal ***
[GlenDows:138352] Signal: Floating point exception (8)
[GlenDows:138352] Signal code: Invalid floating point operation (7)
[GlenDows:138352] Failing at address: 0x7f9c0487cc48
[GlenDows:138352] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9c0aa6d520]
[GlenDows:138352] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f9c0487cc48]
[GlenDows:138352] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9c047fc88a]
[GlenDows:138352] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9c0489ce53]
[GlenDows:138352] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9c04594ab3]
[GlenDows:138352] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9c04651c15]
[GlenDows:138352] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9c04a60303]
[GlenDows:138352] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9c04a69879]
[GlenDows:138352] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9c04a0a628]
[GlenDows:138352] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f9c04a0dc14]
[GlenDows:138352] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9c04a0de99]
[GlenDows:138352] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9c08f26cf3]
[GlenDows:138352] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9c0aa0f64f]
[GlenDows:138352] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f9c0aa1e895]
[GlenDows:138352] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f9c1485dd82]
[GlenDows:138352] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9c1485e255]
[GlenDows:138352] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55afbac7d8d5]
[GlenDows:138352] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9c0b39dceb]
[GlenDows:138352] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9c0b3a3c63]
[GlenDows:138352] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f9c0b3a5b03]
[GlenDows:138352] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9c0b3a66e7]
[GlenDows:138352] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55afbac79daf]
[GlenDows:138352] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9c0aa54d90]
[GlenDows:138352] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9c0aa54e40]
[GlenDows:138352] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55afbac79ea5]
[GlenDows:138352] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 16 04:16 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 16 04:16 MST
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
             time for copying A into supernodes:                0.009273 s
             time for numeric factorization:                    0.000076 s
             total time spent:                                  0.009349 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000057 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000008 s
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
[Passed] (0.0168 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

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
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00496 sec)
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
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000040 s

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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.791043e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.263299e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.414334e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.453878e-13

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
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.334933e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000035 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.791145e-13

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
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.445433e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.601997e-13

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.447367e-13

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
[Passed] (0.0219 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000017 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000011 s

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.00494 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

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
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00482 sec)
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
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000038 s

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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.472785e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000036 s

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
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000042 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.522592e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.861990e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.365730e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000039 s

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
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000041 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.342701e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.325497e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.368528e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000042 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.377097e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.322539e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000041 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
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
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.635734e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.653943e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000041 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.192702e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000041 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.226546e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.762207e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.504779e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000041 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.981563e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468886e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.027662e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000038 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.064071e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.323833e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000011 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.663908e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
[Passed] (0.0277 sec)

Total Time: 0.0815 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 16 04:16 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.78e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.16e-05 sec)
[GlenDows:138366] *** Process received signal ***
[GlenDows:138366] Signal: Floating point exception (8)
[GlenDows:138366] Signal code: Invalid floating point operation (7)
[GlenDows:138366] Failing at address: 0x7f9ee96b1c48
[GlenDows:138366] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9eee77d520]
[GlenDows:138366] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f9ee96b1c48]
[GlenDows:138366] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9ee963188a]
[GlenDows:138366] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9ee96d1e53]
[GlenDows:138366] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9ee93c9ab3]
[GlenDows:138366] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9ee9486c15]
[GlenDows:138366] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9ee9895303]
[GlenDows:138366] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9ee989e879]
[GlenDows:138366] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9ee983f628]
[GlenDows:138366] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f9ee9842c14]
[GlenDows:138366] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9ee9842e99]
[GlenDows:138366] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9eecc36cf3]
[GlenDows:138366] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9eee71f64f]
[GlenDows:138366] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f9eee72e895]
[GlenDows:138366] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f9ef7ee2d82]
[GlenDows:138366] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9ef7ee3255]
[GlenDows:138366] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x559b3f56259b]
[GlenDows:138366] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9eef0adceb]
[GlenDows:138366] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9eef0b3c63]
[GlenDows:138366] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f9eef0b5b03]
[GlenDows:138366] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9eef0b66e7]
[GlenDows:138366] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x559b3f55234f]
[GlenDows:138366] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9eee764d90]
[GlenDows:138366] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9eee764e40]
[GlenDows:138366] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x559b3f552445]
[GlenDows:138366] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 16 04:16 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

[GlenDows:138373] *** Process received signal ***
[GlenDows:138373] Signal: Floating point exception (8)
[GlenDows:138373] Signal code: Invalid floating point operation (7)
[GlenDows:138373] Failing at address: 0x7f95f65fcc48
[GlenDows:138373] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f95fb6c8520]
[GlenDows:138373] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f95f65fcc48]
[GlenDows:138373] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f95f657c88a]
[GlenDows:138373] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f95f661ce53]
[GlenDows:138373] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f95f6314ab3]
[GlenDows:138373] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f95f63d1c15]
[GlenDows:138373] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95f67e0303]
[GlenDows:138373] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95f67e9879]
[GlenDows:138373] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f95f678a628]
[GlenDows:138373] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f95f678dc14]
[GlenDows:138373] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f95f678de99]
[GlenDows:138373] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f95f9b81cf3]
[GlenDows:138373] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f95fb66a64f]
[GlenDows:138373] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f95fb679895]
[GlenDows:138373] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f9604e2dd82]
[GlenDows:138373] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9604e2e255]
[GlenDows:138373] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559303f13ca8]
[GlenDows:138373] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f95fbff8ceb]
[GlenDows:138373] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f95fbffec63]
[GlenDows:138373] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f95fc000b03]
[GlenDows:138373] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f95fc0016e7]
[GlenDows:138373] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x559303ef6c4f]
[GlenDows:138373] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f95fb6afd90]
[GlenDows:138373] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f95fb6afe40]
[GlenDows:138373] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x559303ef6d45]
[GlenDows:138373] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.16 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 16 04:16 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/HelmholtzFilterUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.9e-06)

Running unit tests ...

[GlenDows:138380] *** Process received signal ***
[GlenDows:138380] Signal: Floating point exception (8)
[GlenDows:138380] Signal code: Invalid floating point operation (7)
[GlenDows:138380] Failing at address: 0x7f4fa02a6c48
[GlenDows:138380] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4fa6526520]
[GlenDows:138380] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f4fa02a6c48]
[GlenDows:138380] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4fa022688a]
[GlenDows:138380] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4fa02c6e53]
[GlenDows:138380] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4f9ffbeab3]
[GlenDows:138380] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4fa007bc15]
[GlenDows:138380] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4fa048a303]
[GlenDows:138380] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4fa0493879]
[GlenDows:138380] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4fa0434628]
[GlenDows:138380] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f4fa0437c14]
[GlenDows:138380] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4fa0437e99]
[GlenDows:138380] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4fa49dfcf3]
[GlenDows:138380] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4fa64c864f]
[GlenDows:138380] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f4fa64d7895]
[GlenDows:138380] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f4fb0287d82]
[GlenDows:138380] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4fb0288255]
[GlenDows:138380] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x56270c1635c3]
[GlenDows:138380] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4fa6e56ceb]
[GlenDows:138380] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4fa6e5cc63]
[GlenDows:138380] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f4fa6e5eb03]
[GlenDows:138380] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-hsjvkdn522upz3esfzrc52ps3qbgqjhz/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4fa6e5f6e7]
[GlenDows:138380] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x56270c15abef]
[GlenDows:138380] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4fa650dd90]
[GlenDows:138380] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4fa650de40]
[GlenDows:138380] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x56270c15ace5]
[GlenDows:138380] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.16 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Dec 16 04:16 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/TachoSolverUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runTachoSolverUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.1e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 6.68e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.85e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000028 s
             time for numeric factorization:                    0.000175 s
             total time spent:                                  0.000203 s

ExternalInterface:: factorize time 0.0002549
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000078 s
             total time spent:                                  0.000084 s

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
             total time spent:                                  0.000004 s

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000023 s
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.0007216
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
             total time spent:                                  0.000004 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000028 s
             total time spent:                                  0.000028 s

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

tacho:: solve time (10) = 0.000583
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

ExternalInterface:: analyze time 5.04e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.8e-05
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000115 s
             total time spent:                                  0.000117 s

ExternalInterface:: factorize time 0.0001492
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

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

tacho:: solve time (10) = 0.0006097
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000011 s

results after refactoring (numeric only) matrix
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
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000017 s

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
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.0007286
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00387 sec)

Total Time: 0.00399 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.22 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 16 04:16 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/MeshMapUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests
"runMeshMapUnitTests" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0115 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0101 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00346 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00154 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00703 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000105 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (5.05e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00483 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00447 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00431 sec)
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
 [FAILED]  (0.0016 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00468 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00443 sec)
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
 [FAILED]  (0.00151 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00482 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.243 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (9.13 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 9.44 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[45915,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  11.61 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 16 04:16 MST
"runMeshMapUnitTests" time elapsed: 00:00:11
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-3vaimap/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 16 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (9e-06 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (5e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (3e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (7e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (1e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (1e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (4e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (1e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (2e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (6e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (5.8e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (1.6e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (1.3e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (3e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (1.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (2.3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1e-05 sec)

Total Time: 0.00035 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 16 04:16 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 16 04:16 MST
