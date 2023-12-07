Start testing: Dec 07 02:24 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoMathHelpersUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 07 02:24 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.24e-05)

Running unit tests ...

[GlenDows:111049] *** Process received signal ***
[GlenDows:111049] Signal: Floating point exception (8)
[GlenDows:111049] Signal code: Invalid floating point operation (7)
[GlenDows:111049] Failing at address: 0x7f1503b08c48
[GlenDows:111049] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f150d3cf520]
[GlenDows:111049] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f1503b08c48]
[GlenDows:111049] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1503a8888a]
[GlenDows:111049] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1503b28e53]
[GlenDows:111049] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1503820ab3]
[GlenDows:111049] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f15038ddc15]
[GlenDows:111049] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1503cec303]
[GlenDows:111049] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1503cf5879]
[GlenDows:111049] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1503c96628]
[GlenDows:111049] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f1503c99c14]
[GlenDows:111049] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1503c99e99]
[GlenDows:111049] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f1509ef0e6e]
[GlenDows:111049] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f150d35c4d4]
[GlenDows:111049] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f150d35c409]
[GlenDows:111049] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f152206eb77]
[GlenDows:111049] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f152206ecb9]
[GlenDows:111049] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoMathHelpersUnitTests(+0x19ac2a)[0x561fd0308c2a]
[GlenDows:111049] [17] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x43)[0x561fd0309261]
[GlenDows:111049] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f150de68207]
[GlenDows:111049] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f150de6f291]
[GlenDows:111049] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f150de6d893]
[GlenDows:111049] [21] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f150de6eb89]
[GlenDows:111049] [22] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoMathHelpersUnitTests(main+0x71)[0x561fd0402401]
[GlenDows:111049] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f150d3b6d90]
[GlenDows:111049] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f150d3b6e40]
[GlenDows:111049] [25] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x561fd03089e5]
[GlenDows:111049] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 07 02:24 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BLASUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runBLASUnitTests" start time: Dec 07 02:24 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.19e-05)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.00112 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.39e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (2.93e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (1.6e-05 sec)
[GlenDows:111056] *** Process received signal ***
[GlenDows:111056] Signal: Floating point exception (8)
[GlenDows:111056] Signal code: Invalid floating point operation (7)
[GlenDows:111056] Failing at address: 0x7fe27c18cc48
[GlenDows:111056] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe299c60520]
[GlenDows:111056] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fe27c18cc48]
[GlenDows:111056] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe27c10c88a]
[GlenDows:111056] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe27c1ace53]
[GlenDows:111056] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe27bea4ab3]
[GlenDows:111056] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe27bf61c15]
[GlenDows:111056] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe27c370303]
[GlenDows:111056] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe27c379879]
[GlenDows:111056] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe27c31a628]
[GlenDows:111056] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fe27c31dc14]
[GlenDows:111056] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe27c31de99]
[GlenDows:111056] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fe282280e6e]
[GlenDows:111056] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe2865ab4d4]
[GlenDows:111056] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fe2865ab409]
[GlenDows:111056] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fe29ba12b77]
[GlenDows:111056] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fe29ba12cb9]
[GlenDows:111056] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xb5)[0x55f6fd54933b]
[GlenDows:111056] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fe29a6f9207]
[GlenDows:111056] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fe29a700291]
[GlenDows:111056] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fe29a6fe893]
[GlenDows:111056] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fe29a6ffb89]
[GlenDows:111056] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BLASUnitTests(main+0x71)[0x55f6fd563bfe]
[GlenDows:111056] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe299c47d90]
[GlenDows:111056] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe299c47e40]
[GlenDows:111056] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BLASUnitTests(_start+0x25)[0x55f6fd5480c5]
[GlenDows:111056] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 07 02:25 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroThermalUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runElectroThermalUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.73e-05)

Running unit tests ...

[GlenDows:111063] *** Process received signal ***
[GlenDows:111063] Signal: Floating point exception (8)
[GlenDows:111063] Signal code: Invalid floating point operation (7)
[GlenDows:111063] Failing at address: 0x7f8773549c48
[GlenDows:111063] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f877ce10520]
[GlenDows:111063] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f8773549c48]
[GlenDows:111063] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f87734c988a]
[GlenDows:111063] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8773569e53]
[GlenDows:111063] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8773261ab3]
[GlenDows:111063] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f877331ec15]
[GlenDows:111063] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f877372d303]
[GlenDows:111063] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8773736879]
[GlenDows:111063] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f87736d7628]
[GlenDows:111063] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f87736dac14]
[GlenDows:111063] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f87736dae99]
[GlenDows:111063] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f8779931e6e]
[GlenDows:111063] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f877cd9d4d4]
[GlenDows:111063] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f877cd9d409]
[GlenDows:111063] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f8791aafb77]
[GlenDows:111063] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f8791aafcb9]
[GlenDows:111063] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xb5)[0x555c0869d87f]
[GlenDows:111063] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f877d8a9207]
[GlenDows:111063] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f877d8b0291]
[GlenDows:111063] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f877d8ae893]
[GlenDows:111063] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f877d8afb89]
[GlenDows:111063] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroThermalUnitTests(main+0x71)[0x555c086f4dfe]
[GlenDows:111063] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f877cdf7d90]
[GlenDows:111063] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f877cdf7e40]
[GlenDows:111063] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x555c0869d705]
[GlenDows:111063] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 07 02:25 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/EllipticNitscheUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-05)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.00113 sec)
[GlenDows:111070] *** Process received signal ***
[GlenDows:111070] Signal: Floating point exception (8)
[GlenDows:111070] Signal code: Invalid floating point operation (7)
[GlenDows:111070] Failing at address: 0x7f9c7306dc48
[GlenDows:111070] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9c7c934520]
[GlenDows:111070] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f9c7306dc48]
[GlenDows:111070] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9c72fed88a]
[GlenDows:111070] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9c7308de53]
[GlenDows:111070] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9c72d85ab3]
[GlenDows:111070] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9c72e42c15]
[GlenDows:111070] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9c73251303]
[GlenDows:111070] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9c7325a879]
[GlenDows:111070] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9c731fb628]
[GlenDows:111070] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f9c731fec14]
[GlenDows:111070] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9c731fee99]
[GlenDows:111070] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f9c79455e6e]
[GlenDows:111070] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9c7c8c14d4]
[GlenDows:111070] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f9c7c8c1409]
[GlenDows:111070] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f9c915d3b77]
[GlenDows:111070] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f9c915d3cb9]
[GlenDows:111070] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd6)[0x558ab3ff007a]
[GlenDows:111070] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f9c7d3cd207]
[GlenDows:111070] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f9c7d3d4291]
[GlenDows:111070] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f9c7d3d2893]
[GlenDows:111070] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f9c7d3d3b89]
[GlenDows:111070] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/EllipticNitscheUnitTests(main+0x71)[0x558ab4075c4c]
[GlenDows:111070] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9c7c91bd90]
[GlenDows:111070] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9c7c91be40]
[GlenDows:111070] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x558ab3feeb65]
[GlenDows:111070] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 07 02:25 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/LinearMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-05)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000867 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000341 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (0.00012 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (0.000254 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000154 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (0.000151 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (0.000148 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (0.000157 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (0.000152 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (0.000152 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (0.000174 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000364 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (0.000237 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (0.000245 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (0.000236 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (0.000237 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (0.000237 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (0.000318 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (0.000239 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (0.000238 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (0.000244 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (0.000238 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (0.000238 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (0.000238 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (0.000238 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (0.000237 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (0.000239 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (0.000238 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (0.000238 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (0.000239 sec)

Total Time: 0.00871 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.22 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 07 02:25 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.69e-05)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00114 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (3.42e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000414 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00182 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000271 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00173 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000217 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... 
 tModel.type() == Plato::MaterialModelType::Linear = 1 == true : passed
 tModel.type() == Plato::MaterialModelType::Nonlinear = 1 == true : passed
 tResult_Host(0) == 1.234 = 1 == true : passed
 tResult_Host(0) == 1.234 = 1 == true : passed
 tScalarResult_Host(0) == -1.234 = 1 == true : passed
 tScalarResult_Host(1) == 1.234 = 1 == true : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(2.345, 2.345) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(2.345, 2.345) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(4.567, 4.567) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(2.345, 2.345) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(3.456, 3.456) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(4.567, 4.567) = 0
          <= tol = 1e-06 : passed
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 1 == true : passed
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 1 == true : passed
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMaterialModelTest.cpp:1078
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 1 == true : passed
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 1 == true : passed
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMaterialModelTest.cpp:1078
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMaterialModelTest.cpp:1078
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 0 == true : FAILED ==> /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMaterialModelTest.cpp:1078
 tRank4VoigtResult_Host(0, i, j) == tRank4VoigtGold[i][j] = 1 == true : passed
 tScalarResult_Host(0) == 1.234 = 1 == true : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(2.345, 2.345) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(2.345, 2.345) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(4.567, 4.567) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(0, 0) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(0, i, j), tTensorGold1[i][j])
        = rel_err(2.345, 2.345) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(1, i, j), tTensorGold2[i][j])
        = rel_err(3.456, 3.456) = 0
          <= tol = 1e-06 : passed
 
 Check: rel_err(tTensorResult_Host(2, i, j), tTensorGold3[i][j])
        = rel_err(4.567, 4.567) = 0
          <= tol = 1e-06 : passed
 [FAILED]  (0.00113 sec) PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMaterialModelTest.cpp:897
 

The following tests FAILED:
    7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... 

Total Time: 0.00783 sec

Summary: total = 8, run = 8, passed = 7, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[7718,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =   2.21 sec
----------------------------------------------------------
Test Failed.
"runPlatoMaterialModelUnitTests" end time: Dec 07 02:25 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/MaterialBasisUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runMaterialBasisUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.36e-05)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000994 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.00042 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000251 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000266 sec)

Total Time: 0.00233 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 07 02:25 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ReadDataUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runReadDataUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.77e-05)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (2.28e-05 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (9.4e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (2.5e-05 sec)
[GlenDows:111098] *** Process received signal ***
[GlenDows:111098] Signal: Floating point exception (8)
[GlenDows:111098] Signal code: Invalid floating point operation (7)
[GlenDows:111098] Failing at address: 0x7f6121472c48
[GlenDows:111098] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f612afdc520]
[GlenDows:111098] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f6121472c48]
[GlenDows:111098] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f61213f288a]
[GlenDows:111098] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6121492e53]
[GlenDows:111098] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f612118aab3]
[GlenDows:111098] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6121247c15]
[GlenDows:111098] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6121656303]
[GlenDows:111098] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f612165f879]
[GlenDows:111098] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6121600628]
[GlenDows:111098] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f6121603c14]
[GlenDows:111098] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6121603e99]
[GlenDows:111098] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f6127afde6e]
[GlenDows:111098] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f612af694d4]
[GlenDows:111098] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f612af69409]
[GlenDows:111098] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f613f9d8b77]
[GlenDows:111098] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f613f9d8cb9]
[GlenDows:111098] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x22a)[0x557be614113a]
[GlenDows:111098] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f612ba75207]
[GlenDows:111098] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f612ba7c291]
[GlenDows:111098] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f612ba7a893]
[GlenDows:111098] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f612ba7bb89]
[GlenDows:111098] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ReadDataUnitTests(main+0x71)[0x557be6180130]
[GlenDows:111098] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f612afc3d90]
[GlenDows:111098] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f612afc3e40]
[GlenDows:111098] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ReadDataUnitTests(_start+0x25)[0x557be613f465]
[GlenDows:111098] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 07 02:25 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoSpatialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.63e-05)

Running unit tests ...

[GlenDows:111105] *** Process received signal ***
[GlenDows:111105] Signal: Floating point exception (8)
[GlenDows:111105] Signal code: Invalid floating point operation (7)
[GlenDows:111105] Failing at address: 0x7f8f63844c48
[GlenDows:111105] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8f6d10b520]
[GlenDows:111105] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f8f63844c48]
[GlenDows:111105] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8f637c488a]
[GlenDows:111105] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8f63864e53]
[GlenDows:111105] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8f6355cab3]
[GlenDows:111105] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8f63619c15]
[GlenDows:111105] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8f63a28303]
[GlenDows:111105] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8f63a31879]
[GlenDows:111105] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8f639d2628]
[GlenDows:111105] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f8f639d5c14]
[GlenDows:111105] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8f639d5e99]
[GlenDows:111105] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f8f69c2ce6e]
[GlenDows:111105] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8f6d0984d4]
[GlenDows:111105] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f8f6d098409]
[GlenDows:111105] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f8f81daab77]
[GlenDows:111105] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f8f81daacb9]
[GlenDows:111105] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x139)[0x55c92c6fa70f]
[GlenDows:111105] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f8f6dba4207]
[GlenDows:111105] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f8f6dbab291]
[GlenDows:111105] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f8f6dba9893]
[GlenDows:111105] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f8f6dbaab89]
[GlenDows:111105] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoSpatialModelUnitTests(main+0x71)[0x55c92c748750]
[GlenDows:111105] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8f6d0f2d90]
[GlenDows:111105] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8f6d0f2e40]
[GlenDows:111105] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55c92c6fa505]
[GlenDows:111105] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 07 02:25 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElementUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runElementUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.16e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (1.01e-05 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (5.3e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (4.75e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (3.12e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (4.4e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (4e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (1.6e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (2.38e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (5.4e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (4.5e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (7.6e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (0.000109 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (1.53e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000371 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000362 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (3.2e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (5e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (4.2e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (1.29e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (7.3e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000228 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (0.000116 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.19e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (5.1e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (4.7e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.74e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (1.18e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (1.69e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (6.04e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (4.1e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.66e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (1.2e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (4.4e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (7.23e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.39e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (4.7e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.21e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (1.22e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (4.5e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (6.8e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (6.38e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (0.000106 sec)
[GlenDows:111112] *** Process received signal ***
[GlenDows:111112] Signal: Floating point exception (8)
[GlenDows:111112] Signal code: Invalid floating point operation (7)
[GlenDows:111112] Failing at address: 0x7fc1a955cc48
[GlenDows:111112] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc1c710a520]
[GlenDows:111112] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fc1a955cc48]
[GlenDows:111112] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc1a94dc88a]
[GlenDows:111112] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc1a957ce53]
[GlenDows:111112] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc1a9274ab3]
[GlenDows:111112] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc1a9331c15]
[GlenDows:111112] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc1a9740303]
[GlenDows:111112] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc1a9749879]
[GlenDows:111112] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc1a96ea628]
[GlenDows:111112] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fc1a96edc14]
[GlenDows:111112] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc1a96ede99]
[GlenDows:111112] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fc1afadbe6e]
[GlenDows:111112] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc1b3a554d4]
[GlenDows:111112] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fc1b3a55409]
[GlenDows:111112] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fc1c7ee8b77]
[GlenDows:111112] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fc1c7ee8cb9]
[GlenDows:111112] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc1)[0x55ed26f5a82f]
[GlenDows:111112] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fc1c7ba3207]
[GlenDows:111112] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fc1c7baa291]
[GlenDows:111112] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fc1c7ba8893]
[GlenDows:111112] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fc1c7ba9b89]
[GlenDows:111112] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElementUnitTests(main+0x71)[0x55ed26fcfe75]
[GlenDows:111112] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc1c70f1d90]
[GlenDows:111112] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc1c70f1e40]
[GlenDows:111112] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElementUnitTests(_start+0x25)[0x55ed26f383e5]
[GlenDows:111112] *** End of error message ***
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
"runElementUnitTests" end time: Dec 07 02:25 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/PlatoMathTypesUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.02e-05)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000473 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (8.4e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (3.72e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.06e-05 sec)

Total Time: 0.00101 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 07 02:25 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/TensorNormUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runTensorNormUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.34e-05)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000785 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000264 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000248 sec)

Total Time: 0.00162 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 07 02:25 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.49e-05)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (1.27e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (7.8e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (5.6e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (6e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.36e-05 sec)

Total Time: 0.000599 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 07 02:25 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runThermostaticUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.11e-05)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000625 sec)
[GlenDows:111140] *** Process received signal ***
[GlenDows:111140] Signal: Floating point exception (8)
[GlenDows:111140] Signal code: Invalid floating point operation (7)
[GlenDows:111140] Failing at address: 0x7fd6dc217c48
[GlenDows:111140] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd6e5ade520]
[GlenDows:111140] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fd6dc217c48]
[GlenDows:111140] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd6dc19788a]
[GlenDows:111140] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd6dc237e53]
[GlenDows:111140] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd6dbf2fab3]
[GlenDows:111140] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd6dbfecc15]
[GlenDows:111140] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd6dc3fb303]
[GlenDows:111140] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd6dc404879]
[GlenDows:111140] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd6dc3a5628]
[GlenDows:111140] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fd6dc3a8c14]
[GlenDows:111140] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd6dc3a8e99]
[GlenDows:111140] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fd6e25ffe6e]
[GlenDows:111140] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd6e5a6b4d4]
[GlenDows:111140] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fd6e5a6b409]
[GlenDows:111140] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fd6fa77db77]
[GlenDows:111140] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fd6fa77dcb9]
[GlenDows:111140] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc9)[0x5606c6ff636b]
[GlenDows:111140] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fd6e6577207]
[GlenDows:111140] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fd6e657e291]
[GlenDows:111140] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fd6e657c893]
[GlenDows:111140] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fd6e657db89]
[GlenDows:111140] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermostaticUnitTests(main+0x71)[0x5606c707e8e9]
[GlenDows:111140] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd6e5ac5d90]
[GlenDows:111140] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd6e5ac5e40]
[GlenDows:111140] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5606c6ff38e5]
[GlenDows:111140] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 07 02:25 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runElastostaticUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.28e-05)

Running unit tests ...

[GlenDows:111147] *** Process received signal ***
[GlenDows:111147] Signal: Floating point exception (8)
[GlenDows:111147] Signal code: Invalid floating point operation (7)
[GlenDows:111147] Failing at address: 0x7f495e20bc48
[GlenDows:111147] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4967ad2520]
[GlenDows:111147] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f495e20bc48]
[GlenDows:111147] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f495e18b88a]
[GlenDows:111147] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f495e22be53]
[GlenDows:111147] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f495df23ab3]
[GlenDows:111147] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f495dfe0c15]
[GlenDows:111147] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f495e3ef303]
[GlenDows:111147] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f495e3f8879]
[GlenDows:111147] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f495e399628]
[GlenDows:111147] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f495e39cc14]
[GlenDows:111147] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f495e39ce99]
[GlenDows:111147] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f49645f3e6e]
[GlenDows:111147] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4967a5f4d4]
[GlenDows:111147] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f4967a5f409]
[GlenDows:111147] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f497c771b77]
[GlenDows:111147] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f497c771cb9]
[GlenDows:111147] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x139)[0x562122906089]
[GlenDows:111147] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f496856b207]
[GlenDows:111147] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f4968572291]
[GlenDows:111147] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f4968570893]
[GlenDows:111147] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f4968571b89]
[GlenDows:111147] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticUnitTests(main+0x71)[0x562122979d51]
[GlenDows:111147] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4967ab9d90]
[GlenDows:111147] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4967ab9e40]
[GlenDows:111147] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5621228f6725]
[GlenDows:111147] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 07 02:25 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/Elastic_Tet10UnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.99e-05)

Running unit tests ...

[GlenDows:111154] *** Process received signal ***
[GlenDows:111154] Signal: Floating point exception (8)
[GlenDows:111154] Signal code: Invalid floating point operation (7)
[GlenDows:111154] Failing at address: 0x7fcfa296bc48
[GlenDows:111154] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcfac232520]
[GlenDows:111154] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fcfa296bc48]
[GlenDows:111154] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcfa28eb88a]
[GlenDows:111154] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcfa298be53]
[GlenDows:111154] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcfa2683ab3]
[GlenDows:111154] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcfa2740c15]
[GlenDows:111154] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcfa2b4f303]
[GlenDows:111154] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcfa2b58879]
[GlenDows:111154] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcfa2af9628]
[GlenDows:111154] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fcfa2afcc14]
[GlenDows:111154] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcfa2afce99]
[GlenDows:111154] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fcfa8d53e6e]
[GlenDows:111154] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcfac1bf4d4]
[GlenDows:111154] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fcfac1bf409]
[GlenDows:111154] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fcfc0ed1b77]
[GlenDows:111154] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fcfc0ed1cb9]
[GlenDows:111154] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x12f)[0x558ce7f89ce5]
[GlenDows:111154] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fcfacccb207]
[GlenDows:111154] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fcfaccd2291]
[GlenDows:111154] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fcfaccd0893]
[GlenDows:111154] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fcfaccd1b89]
[GlenDows:111154] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/Elastic_Tet10UnitTests(main+0x71)[0x558ce7ff3c17]
[GlenDows:111154] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcfac219d90]
[GlenDows:111154] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcfac219e40]
[GlenDows:111154] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x558ce7f78625]
[GlenDows:111154] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 07 02:25 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runThermoelasticUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.04e-05)

Running unit tests ...

[GlenDows:111161] *** Process received signal ***
[GlenDows:111161] Signal: Floating point exception (8)
[GlenDows:111161] Signal code: Invalid floating point operation (7)
[GlenDows:111161] Failing at address: 0x7f43491b0c48
[GlenDows:111161] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4352a77520]
[GlenDows:111161] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f43491b0c48]
[GlenDows:111161] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f434913088a]
[GlenDows:111161] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f43491d0e53]
[GlenDows:111161] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4348ec8ab3]
[GlenDows:111161] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4348f85c15]
[GlenDows:111161] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4349394303]
[GlenDows:111161] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f434939d879]
[GlenDows:111161] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f434933e628]
[GlenDows:111161] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f4349341c14]
[GlenDows:111161] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4349341e99]
[GlenDows:111161] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f434f598e6e]
[GlenDows:111161] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4352a044d4]
[GlenDows:111161] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f4352a04409]
[GlenDows:111161] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0xe2)[0x7f4367716de6]
[GlenDows:111161] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd8)[0x55585b89c698]
[GlenDows:111161] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f4353510207]
[GlenDows:111161] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f4353517291]
[GlenDows:111161] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f4353515893]
[GlenDows:111161] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f4353516b89]
[GlenDows:111161] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelasticUnitTests(main+0x71)[0x55585b8d2a53]
[GlenDows:111161] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4352a5ed90]
[GlenDows:111161] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4352a5ee40]
[GlenDows:111161] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55585b8985c5]
[GlenDows:111161] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 07 02:25 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runAugLagStressUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.96e-05)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000103 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (4.51e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (8.32e-05 sec)
[GlenDows:111168] *** Process received signal ***
[GlenDows:111168] Signal: Floating point exception (8)
[GlenDows:111168] Signal code: Invalid floating point operation (7)
[GlenDows:111168] Failing at address: 0x7fdc3e08ec48
[GlenDows:111168] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdc47301520]
[GlenDows:111168] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fdc3e08ec48]
[GlenDows:111168] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdc3e00e88a]
[GlenDows:111168] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdc3e0aee53]
[GlenDows:111168] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdc3dda6ab3]
[GlenDows:111168] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdc3de63c15]
[GlenDows:111168] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdc3e272303]
[GlenDows:111168] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdc3e27b879]
[GlenDows:111168] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdc3e21c628]
[GlenDows:111168] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fdc3e21fc14]
[GlenDows:111168] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdc3e21fe99]
[GlenDows:111168] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fdc43e22e6e]
[GlenDows:111168] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdc4728e4d4]
[GlenDows:111168] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fdc4728e409]
[GlenDows:111168] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fdc5d217b77]
[GlenDows:111168] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fdc5d217cb9]
[GlenDows:111168] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55fcaaada8a7]
[GlenDows:111168] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fdc47d9a207]
[GlenDows:111168] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fdc47da1291]
[GlenDows:111168] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fdc47d9f893]
[GlenDows:111168] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fdc47da0b89]
[GlenDows:111168] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressUnitTests(main+0x71)[0x55fcaab7c2ca]
[GlenDows:111168] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdc472e8d90]
[GlenDows:111168] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdc472e8e40]
[GlenDows:111168] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55fcaaad62c5]
[GlenDows:111168] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 07 02:25 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectrostaticsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runElectrostaticsUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.93e-05)

Running unit tests ...

[GlenDows:111175] *** Process received signal ***
[GlenDows:111175] Signal: Floating point exception (8)
[GlenDows:111175] Signal code: Invalid floating point operation (7)
[GlenDows:111175] Failing at address: 0x7fc1e0b25c48
[GlenDows:111175] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc1ea3ec520]
[GlenDows:111175] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fc1e0b25c48]
[GlenDows:111175] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc1e0aa588a]
[GlenDows:111175] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc1e0b45e53]
[GlenDows:111175] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc1e083dab3]
[GlenDows:111175] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc1e08fac15]
[GlenDows:111175] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc1e0d09303]
[GlenDows:111175] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc1e0d12879]
[GlenDows:111175] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc1e0cb3628]
[GlenDows:111175] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fc1e0cb6c14]
[GlenDows:111175] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc1e0cb6e99]
[GlenDows:111175] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fc1e6f0de6e]
[GlenDows:111175] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc1ea3794d4]
[GlenDows:111175] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fc1ea379409]
[GlenDows:111175] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fc1ff08bb77]
[GlenDows:111175] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fc1ff08bcb9]
[GlenDows:111175] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc9)[0x5637bc3e19d3]
[GlenDows:111175] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fc1eae85207]
[GlenDows:111175] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fc1eae8c291]
[GlenDows:111175] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fc1eae8a893]
[GlenDows:111175] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fc1eae8bb89]
[GlenDows:111175] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectrostaticsUnitTests(main+0x71)[0x5637bc43e52b]
[GlenDows:111175] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc1ea3d3d90]
[GlenDows:111175] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc1ea3d3e40]
[GlenDows:111175] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5637bc3e1845]
[GlenDows:111175] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 07 02:25 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runElectroelasticUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8e-06)

Running unit tests ...

[GlenDows:111182] *** Process received signal ***
[GlenDows:111182] Signal: Floating point exception (8)
[GlenDows:111182] Signal code: Invalid floating point operation (7)
[GlenDows:111182] Failing at address: 0x7eff4fe3ec48
[GlenDows:111182] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7eff59705520]
[GlenDows:111182] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7eff4fe3ec48]
[GlenDows:111182] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7eff4fdbe88a]
[GlenDows:111182] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7eff4fe5ee53]
[GlenDows:111182] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7eff4fb56ab3]
[GlenDows:111182] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7eff4fc13c15]
[GlenDows:111182] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7eff50022303]
[GlenDows:111182] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7eff5002b879]
[GlenDows:111182] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7eff4ffcc628]
[GlenDows:111182] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7eff4ffcfc14]
[GlenDows:111182] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7eff4ffcfe99]
[GlenDows:111182] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7eff56226e6e]
[GlenDows:111182] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7eff596924d4]
[GlenDows:111182] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7eff59692409]
[GlenDows:111182] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7eff6e3a4b77]
[GlenDows:111182] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7eff6e3a4cb9]
[GlenDows:111182] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xfc)[0x55f07c3b2972]
[GlenDows:111182] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7eff5a19e207]
[GlenDows:111182] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7eff5a1a5291]
[GlenDows:111182] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7eff5a1a3893]
[GlenDows:111182] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7eff5a1a4b89]
[GlenDows:111182] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroelasticUnitTests(main+0x71)[0x55f07c3e79bb]
[GlenDows:111182] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7eff596ecd90]
[GlenDows:111182] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7eff596ece40]
[GlenDows:111182] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55f07c3b2505]
[GlenDows:111182] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 07 02:25 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolutionFunctionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.67e-05)

Running unit tests ...

[GlenDows:111189] *** Process received signal ***
[GlenDows:111189] Signal: Floating point exception (8)
[GlenDows:111189] Signal code: Invalid floating point operation (7)
[GlenDows:111189] Failing at address: 0x7f4c75113c48
[GlenDows:111189] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4c7e9da520]
[GlenDows:111189] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f4c75113c48]
[GlenDows:111189] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4c7509388a]
[GlenDows:111189] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4c75133e53]
[GlenDows:111189] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4c74e2bab3]
[GlenDows:111189] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4c74ee8c15]
[GlenDows:111189] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4c752f7303]
[GlenDows:111189] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4c75300879]
[GlenDows:111189] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4c752a1628]
[GlenDows:111189] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f4c752a4c14]
[GlenDows:111189] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4c752a4e99]
[GlenDows:111189] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f4c7b4fbe6e]
[GlenDows:111189] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4c7e9674d4]
[GlenDows:111189] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f4c7e967409]
[GlenDows:111189] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0xe2)[0x7f4c93679de6]
[GlenDows:111189] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xbe)[0x557978b027ec]
[GlenDows:111189] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f4c7f473207]
[GlenDows:111189] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f4c7f47a291]
[GlenDows:111189] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f4c7f478893]
[GlenDows:111189] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f4c7f479b89]
[GlenDows:111189] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolutionFunctionUnitTests(main+0x71)[0x557978b3cd09]
[GlenDows:111189] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4c7e9c1d90]
[GlenDows:111189] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4c7e9c1e40]
[GlenDows:111189] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x557978b02485]
[GlenDows:111189] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 07 02:25 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolverInterfaceUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.3e-05)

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
             time for copying A into supernodes:                0.001488 s
             time for numeric factorization:                    0.000901 s
             total time spent:                                  0.002389 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000441 s
             time for numeric solve:                            0.000908 s
             total time spent:                                  0.001349 s

TachoSolver: Release
====================
[Passed] (0.00576 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000461 sec)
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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000012 s

TachoSolver: Release
====================
[Passed] (0.000684 sec)
[GlenDows:111196] *** Process received signal ***
[GlenDows:111196] Signal: Floating point exception (8)
[GlenDows:111196] Signal code: Invalid floating point operation (7)
[GlenDows:111196] Failing at address: 0x7fde6aed6c48
[GlenDows:111196] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fde739d1520]
[GlenDows:111196] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fde6aed6c48]
[GlenDows:111196] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fde6ae5688a]
[GlenDows:111196] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fde6aef6e53]
[GlenDows:111196] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fde6abeeab3]
[GlenDows:111196] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fde6acabc15]
[GlenDows:111196] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fde6b0ba303]
[GlenDows:111196] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fde6b0c3879]
[GlenDows:111196] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fde6b064628]
[GlenDows:111196] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fde6b067c14]
[GlenDows:111196] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fde6b067e99]
[GlenDows:111196] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fde704f2e6e]
[GlenDows:111196] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fde7395e4d4]
[GlenDows:111196] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fde7395e409]
[GlenDows:111196] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fde8a076b77]
[GlenDows:111196] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fde8a076cb9]
[GlenDows:111196] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xb7)[0x55e68a1b9cb9]
[GlenDows:111196] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fde7446a207]
[GlenDows:111196] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fde74471291]
[GlenDows:111196] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fde7446f893]
[GlenDows:111196] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fde74470b89]
[GlenDows:111196] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolverInterfaceUnitTests(main+0x71)[0x55e68a22d28b]
[GlenDows:111196] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fde739b8d90]
[GlenDows:111196] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fde739b8e40]
[GlenDows:111196] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55e68a1b7805]
[GlenDows:111196] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 07 02:25 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.79e-05)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000771 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000123 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00015 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (7.48e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (6.87e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (9.64e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000104 sec)
[GlenDows:111203] *** Process received signal ***
[GlenDows:111203] Signal: Floating point exception (8)
[GlenDows:111203] Signal code: Invalid floating point operation (7)
[GlenDows:111203] Failing at address: 0x7f36556f6c48
[GlenDows:111203] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f365e969520]
[GlenDows:111203] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f36556f6c48]
[GlenDows:111203] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f365567688a]
[GlenDows:111203] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3655716e53]
[GlenDows:111203] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f365540eab3]
[GlenDows:111203] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f36554cbc15]
[GlenDows:111203] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f36558da303]
[GlenDows:111203] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f36558e3879]
[GlenDows:111203] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3655884628]
[GlenDows:111203] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f3655887c14]
[GlenDows:111203] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3655887e99]
[GlenDows:111203] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f365b48ae6e]
[GlenDows:111203] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f365e8f64d4]
[GlenDows:111203] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f365e8f6409]
[GlenDows:111203] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f367487fb77]
[GlenDows:111203] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f367487fcb9]
[GlenDows:111203] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55805d0d1eb7]
[GlenDows:111203] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f365f402207]
[GlenDows:111203] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f365f409291]
[GlenDows:111203] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f365f407893]
[GlenDows:111203] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f365f408b89]
[GlenDows:111203] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressCriterionUnitTests(main+0x71)[0x55805d1390c8]
[GlenDows:111203] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f365e950d90]
[GlenDows:111203] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f365e950e40]
[GlenDows:111203] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55805d0cbba5]
[GlenDows:111203] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 07 02:25 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/MultipointConstraintUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.85e-05)

Running unit tests ...

[GlenDows:111210] *** Process received signal ***
[GlenDows:111210] Signal: Floating point exception (8)
[GlenDows:111210] Signal code: Invalid floating point operation (7)
[GlenDows:111210] Failing at address: 0x7f4cb6f47c48
[GlenDows:111210] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4cc007a520]
[GlenDows:111210] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f4cb6f47c48]
[GlenDows:111210] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4cb6ec788a]
[GlenDows:111210] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4cb6f67e53]
[GlenDows:111210] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4cb6c5fab3]
[GlenDows:111210] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4cb6d1cc15]
[GlenDows:111210] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4cb712b303]
[GlenDows:111210] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4cb7134879]
[GlenDows:111210] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4cb70d5628]
[GlenDows:111210] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f4cb70d8c14]
[GlenDows:111210] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4cb70d8e99]
[GlenDows:111210] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f4cbcb9be6e]
[GlenDows:111210] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4cc00074d4]
[GlenDows:111210] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f4cc0007409]
[GlenDows:111210] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f4cd60d0b77]
[GlenDows:111210] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f4cd60d0cb9]
[GlenDows:111210] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x114)[0x562d456ee8fe]
[GlenDows:111210] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f4cc0b13207]
[GlenDows:111210] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f4cc0b1a291]
[GlenDows:111210] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f4cc0b18893]
[GlenDows:111210] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f4cc0b19b89]
[GlenDows:111210] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/MultipointConstraintUnitTests(main+0x71)[0x562d457443d4]
[GlenDows:111210] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4cc0061d90]
[GlenDows:111210] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4cc0061e40]
[GlenDows:111210] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x562d456ee725]
[GlenDows:111210] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 07 02:25 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.6e-05)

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
             time for copying A into supernodes:                0.000272 s
             time for numeric factorization:                    0.000150 s
             total time spent:                                  0.000423 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000065 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.067794e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000037 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000016 s

TachoSolver: Release
====================
[Passed] (0.0279 sec)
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
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000027 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000023 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000049 s

TachoSolver: Release
====================
[Passed] (0.0161 sec)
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
             time for copying A into supernodes:                0.000056 s
             time for numeric factorization:                    0.000338 s
             total time spent:                                  0.000394 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.089379e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000053 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000014 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.849784e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000045 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.599059e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000045 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.739131e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000045 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.312951e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.765537e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.481760e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000045 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.129010e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000045 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.260885e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.602035e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000053 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000100 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.420581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000055 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000102 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000022 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000032 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.467757e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000053 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.564946e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000045 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.623346e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000049 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.518338e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.323123e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.504468e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.890388e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.721274e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385897e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.732430e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.889147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.276172e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.406086e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.471372e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.76765286e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     1.24700250e-12
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.08979492e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     3.99111855e-11
1.00000000e-05     8.76490047e+00     8.76490046e+00     2.10355999e-09
1.00000000e-06     8.76490047e+00     8.76490048e+00     9.32433686e-09
TachoSolver: Release
====================
[Passed] (0.228 sec)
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
             time for copying A into supernodes:                0.000086 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000095 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.067794e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000037 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000027 s
             total time spent:                                  0.000048 s

TachoSolver: Release
====================
[Passed] (0.017 sec)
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
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000009 s
             total time spent:                                  0.000044 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000018 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000013 s

TachoSolver: Release
====================
[Passed] (0.0164 sec)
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
             time for copying A into supernodes:                0.000055 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000017 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.646567e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000050 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000013 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000045 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000065 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.408422e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.405435e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.431250e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.095339e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.717875e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.534304e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.063406e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.534798e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.880774e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000066 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.654407e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 2.010069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000074 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000120 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.150988e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000059 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.316902e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.302280e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.259831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000048 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.127986e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000048 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.952385e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.889416e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000048 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.425336e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000049 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.760121e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000048 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000070 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.709232e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000049 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.258094e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000047 s
             time for numeric factorization:                    0.000022 s
             total time spent:                                  0.000069 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.030900e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000046 s
             time for numeric factorization:                    0.000021 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.377076e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     7.25197680e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     1.37712064e-12
1.00000000e-03     2.24863477e+00     2.24863477e+00     9.22240062e-12
1.00000000e-04     2.24863477e+00     2.24863477e+00     1.96243022e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     7.92802712e-10
1.00000000e-06     2.24863477e+00     2.24863478e+00     1.07387139e-08
TachoSolver: Release
====================
[Passed] (0.236 sec)

Total Time: 0.542 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.74 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 07 02:25 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.98e-05)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000106 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (4.4e-05 sec)
[GlenDows:111224] *** Process received signal ***
[GlenDows:111224] Signal: Floating point exception (8)
[GlenDows:111224] Signal code: Invalid floating point operation (7)
[GlenDows:111224] Failing at address: 0x7fc4bf2b4c48
[GlenDows:111224] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc4c8b7b520]
[GlenDows:111224] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fc4bf2b4c48]
[GlenDows:111224] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc4bf23488a]
[GlenDows:111224] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc4bf2d4e53]
[GlenDows:111224] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc4befccab3]
[GlenDows:111224] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc4bf089c15]
[GlenDows:111224] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc4bf498303]
[GlenDows:111224] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc4bf4a1879]
[GlenDows:111224] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc4bf442628]
[GlenDows:111224] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fc4bf445c14]
[GlenDows:111224] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc4bf445e99]
[GlenDows:111224] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7fc4c569ce6e]
[GlenDows:111224] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc4c8b084d4]
[GlenDows:111224] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7fc4c8b08409]
[GlenDows:111224] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7fc4dd81ab77]
[GlenDows:111224] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7fc4dd81acb9]
[GlenDows:111224] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x558b8f90449d]
[GlenDows:111224] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7fc4c9614207]
[GlenDows:111224] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7fc4c961b291]
[GlenDows:111224] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7fc4c9619893]
[GlenDows:111224] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7fc4c961ab89]
[GlenDows:111224] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x71)[0x558b8f9802a9]
[GlenDows:111224] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc4c8b62d90]
[GlenDows:111224] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc4c8b62e40]
[GlenDows:111224] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x558b8f9026c5]
[GlenDows:111224] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 07 02:25 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.32e-05)

Running unit tests ...

[GlenDows:111231] *** Process received signal ***
[GlenDows:111231] Signal: Floating point exception (8)
[GlenDows:111231] Signal code: Invalid floating point operation (7)
[GlenDows:111231] Failing at address: 0x7f43f3a58c48
[GlenDows:111231] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f43fd31f520]
[GlenDows:111231] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f43f3a58c48]
[GlenDows:111231] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f43f39d888a]
[GlenDows:111231] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f43f3a78e53]
[GlenDows:111231] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f43f3770ab3]
[GlenDows:111231] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f43f382dc15]
[GlenDows:111231] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f43f3c3c303]
[GlenDows:111231] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f43f3c45879]
[GlenDows:111231] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f43f3be6628]
[GlenDows:111231] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f43f3be9c14]
[GlenDows:111231] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f43f3be9e99]
[GlenDows:111231] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f43f9e40e6e]
[GlenDows:111231] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f43fd2ac4d4]
[GlenDows:111231] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f43fd2ac409]
[GlenDows:111231] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f4411fbeb77]
[GlenDows:111231] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f4411fbecb9]
[GlenDows:111231] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55cd77fe01e1]
[GlenDows:111231] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f43fddb8207]
[GlenDows:111231] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f43fddbf291]
[GlenDows:111231] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f43fddbd893]
[GlenDows:111231] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f43fddbeb89]
[GlenDows:111231] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x71)[0x55cd780686e3]
[GlenDows:111231] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f43fd306d90]
[GlenDows:111231] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f43fd306e40]
[GlenDows:111231] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55cd77fc7825]
[GlenDows:111231] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 07 02:25 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/HelmholtzFilterUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.73e-05)

Running unit tests ...

[GlenDows:111238] *** Process received signal ***
[GlenDows:111238] Signal: Floating point exception (8)
[GlenDows:111238] Signal code: Invalid floating point operation (7)
[GlenDows:111238] Failing at address: 0x7f321aaeac48
[GlenDows:111238] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3223d5d520]
[GlenDows:111238] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f321aaeac48]
[GlenDows:111238] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f321aa6a88a]
[GlenDows:111238] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f321ab0ae53]
[GlenDows:111238] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f321a802ab3]
[GlenDows:111238] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f321a8bfc15]
[GlenDows:111238] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f321acce303]
[GlenDows:111238] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f321acd7879]
[GlenDows:111238] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f321ac78628]
[GlenDows:111238] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f321ac7bc14]
[GlenDows:111238] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f321ac7be99]
[GlenDows:111238] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libexodus.so.14(ex_create_int+0xf6)[0x7f322087ee6e]
[GlenDows:111238] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3223cea4d4]
[GlenDows:111238] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x170)[0x7f3223cea409]
[GlenDows:111238] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x9d)[0x7f3239c73b77]
[GlenDows:111238] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x59)[0x7f3239c73cb9]
[GlenDows:111238] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xb7)[0x55809e972921]
[GlenDows:111238] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x63)[0x7f32247f6207]
[GlenDows:111238] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x37)[0x7f32247fd291]
[GlenDows:111238] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x75d)[0x7f32247fb893]
[GlenDows:111238] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-uex4sdi72hsk4rjmhlhs6thjgsdyu32v/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0xcd)[0x7f32247fcb89]
[GlenDows:111238] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/HelmholtzFilterUnitTests(main+0x71)[0x55809ea6cfb6]
[GlenDows:111238] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3223d44d90]
[GlenDows:111238] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3223d44e40]
[GlenDows:111238] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55809e9727a5]
[GlenDows:111238] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 07 02:25 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/TachoSolverUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runTachoSolverUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 9.57e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.5e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.010227 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.010295 s

ExternalInterface:: factorize time 0.0103539
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000063 s
             time for numeric solve:                            0.000382 s
             total time spent:                                  0.000445 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000006 s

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
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000006 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

tacho:: solve time (10) = 0.0011304
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000020 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000027 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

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
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000005 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000049 s
             total time spent:                                  0.000052 s

tacho:: solve time (10) = 0.000996801
tacho:: relative error = 3.74238e-16
tacho PASS 
TachoSolver: Release
====================
testing double type (non-symmetric matrix)--------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.62e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.2e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000026 s
             time for numeric factorization:                    0.000122 s
             total time spent:                                  0.000148 s

ExternalInterface:: factorize time 0.0001783
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

tacho:: solve time (10) = 0.000825701
tacho:: relative error = 3.41631e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000016 s
             total time spent:                                  0.000024 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000021 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000016 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000021 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000017 s

tacho:: solve time (10) = 0.000798201
tacho:: relative error = 3.74238e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.0153 sec)

Total Time: 0.0156 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.21 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 07 02:25 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/MeshMapUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests
"runMeshMapUnitTests" start time: Dec 07 02:25 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-05)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0194 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0155 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00461 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00215 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.0268 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000102 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (6.4e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.014 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0138 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00942 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /home/hansen/Codes/Morphorm/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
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
 [FAILED]  (0.00223 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.0163 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.012 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /home/hansen/Codes/Morphorm/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(1, 1) = 1.11022e-16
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
        = rel_err(1, 1) = 2.22045e-16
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
 [FAILED]  (0.00253 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.0164 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.351 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (13.1 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 13.6 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[7518,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  15.84 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 07 02:26 MST
"runMeshMapUnitTests" time elapsed: 00:00:15
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-gqag6of/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 07 02:26 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-05)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.4e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (2.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (6e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (5e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (4e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (2.7e-05 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (5e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (5e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.3e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000139 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (4e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (7e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (7.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (2.9e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (0.000118 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (4.5e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (4.6e-05 sec)

Total Time: 0.000937 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 07 02:26 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 07 02:26 MST
