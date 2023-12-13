Start testing: Dec 13 02:57 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoMathHelpersUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 13 02:57 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.4e-06)

Running unit tests ...

[GlenDows:22584] *** Process received signal ***
[GlenDows:22584] Signal: Floating point exception (8)
[GlenDows:22584] Signal code: Invalid floating point operation (7)
[GlenDows:22584] Failing at address: 0x7f79d090bc48
[GlenDows:22584] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f79d59d7520]
[GlenDows:22584] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f79d090bc48]
[GlenDows:22584] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f79d088b88a]
[GlenDows:22584] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f79d092be53]
[GlenDows:22584] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f79d0623ab3]
[GlenDows:22584] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f79d06e0c15]
[GlenDows:22584] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f79d0aef303]
[GlenDows:22584] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f79d0af8879]
[GlenDows:22584] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f79d0a99628]
[GlenDows:22584] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f79d0a9cc14]
[GlenDows:22584] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f79d0a9ce99]
[GlenDows:22584] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f79d3e90cf3]
[GlenDows:22584] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f79d597964f]
[GlenDows:22584] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f79d5988895]
[GlenDows:22584] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f79df13cd82]
[GlenDows:22584] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f79df13d255]
[GlenDows:22584] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoMathHelpersUnitTests(+0x68f6f)[0x55a47e367f6f]
[GlenDows:22584] [17] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55a47e36978d]
[GlenDows:22584] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f79d6307ceb]
[GlenDows:22584] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f79d630dc63]
[GlenDows:22584] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f79d630fb03]
[GlenDows:22584] [21] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f79d63106e7]
[GlenDows:22584] [22] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55a47e33fb8f]
[GlenDows:22584] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f79d59bed90]
[GlenDows:22584] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f79d59bee40]
[GlenDows:22584] [25] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55a47e33fc85]
[GlenDows:22584] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 13 02:58 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BLASUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runBLASUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (9.35e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.74e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000153 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.6e-06 sec)
[GlenDows:22591] *** Process received signal ***
[GlenDows:22591] Signal: Floating point exception (8)
[GlenDows:22591] Signal code: Invalid floating point operation (7)
[GlenDows:22591] Failing at address: 0x7f0fb4d70c48
[GlenDows:22591] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0fc4215520]
[GlenDows:22591] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f0fb4d70c48]
[GlenDows:22591] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0fb4cf088a]
[GlenDows:22591] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0fb4d90e53]
[GlenDows:22591] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0fb4a88ab3]
[GlenDows:22591] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0fb4b45c15]
[GlenDows:22591] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0fb4f54303]
[GlenDows:22591] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0fb4f5d879]
[GlenDows:22591] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0fb4efe628]
[GlenDows:22591] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f0fb4f01c14]
[GlenDows:22591] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0fb4f01e99]
[GlenDows:22591] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0fb849fcf3]
[GlenDows:22591] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0fbb9ce64f]
[GlenDows:22591] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f0fbb9dd895]
[GlenDows:22591] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f0fc5173d82]
[GlenDows:22591] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0fc5174255]
[GlenDows:22591] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5655248efc98]
[GlenDows:22591] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0fc4b45ceb]
[GlenDows:22591] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0fc4b4bc63]
[GlenDows:22591] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f0fc4b4db03]
[GlenDows:22591] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0fc4b4e6e7]
[GlenDows:22591] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BLASUnitTests(main+0x4f)[0x5655248ed9af]
[GlenDows:22591] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0fc41fcd90]
[GlenDows:22591] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0fc41fce40]
[GlenDows:22591] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BLASUnitTests(_start+0x25)[0x5655248edaa5]
[GlenDows:22591] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 13 02:58 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroThermalUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runElectroThermalUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

[GlenDows:22598] *** Process received signal ***
[GlenDows:22598] Signal: Floating point exception (8)
[GlenDows:22598] Signal code: Invalid floating point operation (7)
[GlenDows:22598] Failing at address: 0x7f1f3e99bc48
[GlenDows:22598] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1f43a67520]
[GlenDows:22598] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f1f3e99bc48]
[GlenDows:22598] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1f3e91b88a]
[GlenDows:22598] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1f3e9bbe53]
[GlenDows:22598] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1f3e6b3ab3]
[GlenDows:22598] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1f3e770c15]
[GlenDows:22598] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1f3eb7f303]
[GlenDows:22598] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1f3eb88879]
[GlenDows:22598] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1f3eb29628]
[GlenDows:22598] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f1f3eb2cc14]
[GlenDows:22598] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1f3eb2ce99]
[GlenDows:22598] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1f41f20cf3]
[GlenDows:22598] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1f43a0964f]
[GlenDows:22598] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f1f43a18895]
[GlenDows:22598] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f1f4d1ccd82]
[GlenDows:22598] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1f4d1cd255]
[GlenDows:22598] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55d15dbd16f2]
[GlenDows:22598] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1f44397ceb]
[GlenDows:22598] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1f4439dc63]
[GlenDows:22598] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f1f4439fb03]
[GlenDows:22598] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1f443a06e7]
[GlenDows:22598] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55d15dbcf43f]
[GlenDows:22598] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1f43a4ed90]
[GlenDows:22598] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1f43a4ee40]
[GlenDows:22598] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55d15dbcf535]
[GlenDows:22598] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 13 02:58 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/EllipticNitscheUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.7e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000321 sec)
[GlenDows:22605] *** Process received signal ***
[GlenDows:22605] Signal: Floating point exception (8)
[GlenDows:22605] Signal code: Invalid floating point operation (7)
[GlenDows:22605] Failing at address: 0x7f5989c5dc48
[GlenDows:22605] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f598ed29520]
[GlenDows:22605] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f5989c5dc48]
[GlenDows:22605] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5989bdd88a]
[GlenDows:22605] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5989c7de53]
[GlenDows:22605] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5989975ab3]
[GlenDows:22605] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5989a32c15]
[GlenDows:22605] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5989e41303]
[GlenDows:22605] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5989e4a879]
[GlenDows:22605] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5989deb628]
[GlenDows:22605] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f5989deec14]
[GlenDows:22605] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5989deee99]
[GlenDows:22605] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f598d1e2cf3]
[GlenDows:22605] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f598eccb64f]
[GlenDows:22605] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f598ecda895]
[GlenDows:22605] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f599848ed82]
[GlenDows:22605] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f599848f255]
[GlenDows:22605] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55d26e51ad2e]
[GlenDows:22605] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f598f659ceb]
[GlenDows:22605] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f598f65fc63]
[GlenDows:22605] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f598f661b03]
[GlenDows:22605] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f598f6626e7]
[GlenDows:22605] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55d26e51696f]
[GlenDows:22605] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f598ed10d90]
[GlenDows:22605] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f598ed10e40]
[GlenDows:22605] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55d26e516a65]
[GlenDows:22605] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 13 02:58 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/LinearMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000164 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000126 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (7.39e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (9.45e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (5.01e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.9e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.18e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.97e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (7.56e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.94e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (6.47e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000164 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.21e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.12e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (8.42e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (8.56e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (9.96e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.13e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.95e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (8.82e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (8.88e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (8.85e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (7.36e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (7.34e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (7.47e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.65e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.64e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.59e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.67e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.63e-05 sec)

Total Time: 0.0035 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 13 02:58 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000205 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.44e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000161 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000935 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000135 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000942 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000125 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000291 sec)

Total Time: 0.00312 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 13 02:58 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/MaterialBasisUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runMaterialBasisUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000278 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000139 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000117 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000121 sec)

Total Time: 0.000827 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.12 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 13 02:58 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ReadDataUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runReadDataUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.5e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.2e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.39e-05 sec)
[GlenDows:22633] *** Process received signal ***
[GlenDows:22633] Signal: Floating point exception (8)
[GlenDows:22633] Signal code: Invalid floating point operation (7)
[GlenDows:22633] Failing at address: 0x7f9b19b7ec48
[GlenDows:22633] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9b1ed70520]
[GlenDows:22633] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f9b19b7ec48]
[GlenDows:22633] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9b19afe88a]
[GlenDows:22633] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9b19b9ee53]
[GlenDows:22633] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9b19896ab3]
[GlenDows:22633] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9b19953c15]
[GlenDows:22633] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9b19d62303]
[GlenDows:22633] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9b19d6b879]
[GlenDows:22633] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9b19d0c628]
[GlenDows:22633] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f9b19d0fc14]
[GlenDows:22633] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9b19d0fe99]
[GlenDows:22633] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9b1d229cf3]
[GlenDows:22633] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9b1ed1264f]
[GlenDows:22633] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f9b1ed21895]
[GlenDows:22633] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f9b283afd82]
[GlenDows:22633] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9b283b0255]
[GlenDows:22633] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5624891f2a57]
[GlenDows:22633] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9b1f6a0ceb]
[GlenDows:22633] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9b1f6a6c63]
[GlenDows:22633] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f9b1f6a8b03]
[GlenDows:22633] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9b1f6a96e7]
[GlenDows:22633] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ReadDataUnitTests(main+0x4f)[0x5624891ee57f]
[GlenDows:22633] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9b1ed57d90]
[GlenDows:22633] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9b1ed57e40]
[GlenDows:22633] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ReadDataUnitTests(_start+0x25)[0x5624891ee675]
[GlenDows:22633] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 13 02:58 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoSpatialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

[GlenDows:22640] *** Process received signal ***
[GlenDows:22640] Signal: Floating point exception (8)
[GlenDows:22640] Signal code: Invalid floating point operation (7)
[GlenDows:22640] Failing at address: 0x7f92fcefbc48
[GlenDows:22640] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9301fc7520]
[GlenDows:22640] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f92fcefbc48]
[GlenDows:22640] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f92fce7b88a]
[GlenDows:22640] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f92fcf1be53]
[GlenDows:22640] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f92fcc13ab3]
[GlenDows:22640] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f92fccd0c15]
[GlenDows:22640] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f92fd0df303]
[GlenDows:22640] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f92fd0e8879]
[GlenDows:22640] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f92fd089628]
[GlenDows:22640] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f92fd08cc14]
[GlenDows:22640] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f92fd08ce99]
[GlenDows:22640] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9300480cf3]
[GlenDows:22640] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9301f6964f]
[GlenDows:22640] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f9301f78895]
[GlenDows:22640] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f930b72cd82]
[GlenDows:22640] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f930b72d255]
[GlenDows:22640] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55f68448bb22]
[GlenDows:22640] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f93028f7ceb]
[GlenDows:22640] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f93028fdc63]
[GlenDows:22640] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f93028ffb03]
[GlenDows:22640] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f93029006e7]
[GlenDows:22640] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55f6844893bf]
[GlenDows:22640] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9301faed90]
[GlenDows:22640] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9301faee40]
[GlenDows:22640] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55f6844894b5]
[GlenDows:22640] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 13 02:58 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElementUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runElementUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.11e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.8e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (4.03e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (3.37e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.7e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.9e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.23e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.1e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.6e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (2.15e-05 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (4.94e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (6.1e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000211 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000223 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.6e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.6e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.82e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (5.2e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.3e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000131 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (6.93e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.92e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.9e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.6e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.8e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (1.87e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.8e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (3.94e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.1e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (9.2e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.4e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.3e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.92e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.89e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.3e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.16e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (1.89e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.1e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.7e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.73e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (9.38e-05 sec)
[GlenDows:22647] *** Process received signal ***
[GlenDows:22647] Signal: Floating point exception (8)
[GlenDows:22647] Signal code: Invalid floating point operation (7)
[GlenDows:22647] Failing at address: 0x7f8157972c48
[GlenDows:22647] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8165b41520]
[GlenDows:22647] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f8157972c48]
[GlenDows:22647] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f81578f288a]
[GlenDows:22647] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8157992e53]
[GlenDows:22647] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f815768aab3]
[GlenDows:22647] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8157747c15]
[GlenDows:22647] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8157b56303]
[GlenDows:22647] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8157b5f879]
[GlenDows:22647] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8157b00628]
[GlenDows:22647] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f8157b03c14]
[GlenDows:22647] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8157b03e99]
[GlenDows:22647] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f815b08ecf3]
[GlenDows:22647] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f815d2fa64f]
[GlenDows:22647] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f815d309895]
[GlenDows:22647] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f81665c9d82]
[GlenDows:22647] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f81665ca255]
[GlenDows:22647] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5559bab30348]
[GlenDows:22647] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8166471ceb]
[GlenDows:22647] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8166477c63]
[GlenDows:22647] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f8166479b03]
[GlenDows:22647] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f816647a6e7]
[GlenDows:22647] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElementUnitTests(main+0x4f)[0x5559bab05e6f]
[GlenDows:22647] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8165b28d90]
[GlenDows:22647] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8165b28e40]
[GlenDows:22647] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElementUnitTests(_start+0x25)[0x5559bab05f65]
[GlenDows:22647] *** End of error message ***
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
"runElementUnitTests" end time: Dec 13 02:58 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/PlatoMathTypesUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.5e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000273 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.26e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (2.16e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (5.1e-06 sec)

Total Time: 0.000526 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.10 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 13 02:58 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/TensorNormUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runTensorNormUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000195 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.95e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (8.48e-05 sec)

Total Time: 0.000621 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 13 02:58 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.8e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.5e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.6e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.6e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (2.7e-05 sec)

Total Time: 0.000262 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 13 02:58 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runThermostaticUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000238 sec)
[GlenDows:22675] *** Process received signal ***
[GlenDows:22675] Signal: Floating point exception (8)
[GlenDows:22675] Signal code: Invalid floating point operation (7)
[GlenDows:22675] Failing at address: 0x7fb53f888c48
[GlenDows:22675] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb544954520]
[GlenDows:22675] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fb53f888c48]
[GlenDows:22675] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb53f80888a]
[GlenDows:22675] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb53f8a8e53]
[GlenDows:22675] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb53f5a0ab3]
[GlenDows:22675] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb53f65dc15]
[GlenDows:22675] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb53fa6c303]
[GlenDows:22675] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb53fa75879]
[GlenDows:22675] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb53fa16628]
[GlenDows:22675] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fb53fa19c14]
[GlenDows:22675] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb53fa19e99]
[GlenDows:22675] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb542e0dcf3]
[GlenDows:22675] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb5448f664f]
[GlenDows:22675] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fb544905895]
[GlenDows:22675] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fb54e0b9d82]
[GlenDows:22675] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb54e0ba255]
[GlenDows:22675] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557a881228e8]
[GlenDows:22675] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb545284ceb]
[GlenDows:22675] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb54528ac63]
[GlenDows:22675] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fb54528cb03]
[GlenDows:22675] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb54528d6e7]
[GlenDows:22675] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermostaticUnitTests(main+0x4f)[0x557a881122af]
[GlenDows:22675] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb54493bd90]
[GlenDows:22675] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb54493be40]
[GlenDows:22675] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermostaticUnitTests(_start+0x25)[0x557a881123a5]
[GlenDows:22675] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 13 02:58 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runElastostaticUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.2e-06)

Running unit tests ...

[GlenDows:22682] *** Process received signal ***
[GlenDows:22682] Signal: Floating point exception (8)
[GlenDows:22682] Signal code: Invalid floating point operation (7)
[GlenDows:22682] Failing at address: 0x7fd015ed4c48
[GlenDows:22682] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd01afa0520]
[GlenDows:22682] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fd015ed4c48]
[GlenDows:22682] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd015e5488a]
[GlenDows:22682] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd015ef4e53]
[GlenDows:22682] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd015becab3]
[GlenDows:22682] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd015ca9c15]
[GlenDows:22682] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd0160b8303]
[GlenDows:22682] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd0160c1879]
[GlenDows:22682] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd016062628]
[GlenDows:22682] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fd016065c14]
[GlenDows:22682] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd016065e99]
[GlenDows:22682] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd019459cf3]
[GlenDows:22682] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd01af4264f]
[GlenDows:22682] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fd01af51895]
[GlenDows:22682] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fd024705d82]
[GlenDows:22682] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd024706255]
[GlenDows:22682] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5572d09d7483]
[GlenDows:22682] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd01b8d0ceb]
[GlenDows:22682] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd01b8d6c63]
[GlenDows:22682] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fd01b8d8b03]
[GlenDows:22682] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd01b8d96e7]
[GlenDows:22682] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5572d09c730f]
[GlenDows:22682] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd01af87d90]
[GlenDows:22682] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd01af87e40]
[GlenDows:22682] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5572d09c7405]
[GlenDows:22682] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 13 02:58 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/Elastic_Tet10UnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

[GlenDows:22689] *** Process received signal ***
[GlenDows:22689] Signal: Floating point exception (8)
[GlenDows:22689] Signal code: Invalid floating point operation (7)
[GlenDows:22689] Failing at address: 0x7f64f1bd5c48
[GlenDows:22689] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f64f6ca1520]
[GlenDows:22689] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f64f1bd5c48]
[GlenDows:22689] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f64f1b5588a]
[GlenDows:22689] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f64f1bf5e53]
[GlenDows:22689] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f64f18edab3]
[GlenDows:22689] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f64f19aac15]
[GlenDows:22689] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f64f1db9303]
[GlenDows:22689] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f64f1dc2879]
[GlenDows:22689] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f64f1d63628]
[GlenDows:22689] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f64f1d66c14]
[GlenDows:22689] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f64f1d66e99]
[GlenDows:22689] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f64f515acf3]
[GlenDows:22689] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f64f6c4364f]
[GlenDows:22689] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f64f6c52895]
[GlenDows:22689] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f6500406d82]
[GlenDows:22689] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6500407255]
[GlenDows:22689] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f17f4f2973]
[GlenDows:22689] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f64f75d1ceb]
[GlenDows:22689] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f64f75d7c63]
[GlenDows:22689] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f64f75d9b03]
[GlenDows:22689] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f64f75da6e7]
[GlenDows:22689] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55f17f4ddbcf]
[GlenDows:22689] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f64f6c88d90]
[GlenDows:22689] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f64f6c88e40]
[GlenDows:22689] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55f17f4ddcc5]
[GlenDows:22689] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 13 02:58 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runThermoelasticUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[GlenDows:22696] *** Process received signal ***
[GlenDows:22696] Signal: Floating point exception (8)
[GlenDows:22696] Signal code: Invalid floating point operation (7)
[GlenDows:22696] Failing at address: 0x7ff59e3dcc48
[GlenDows:22696] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff5a34a8520]
[GlenDows:22696] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff59e3dcc48]
[GlenDows:22696] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff59e35c88a]
[GlenDows:22696] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff59e3fce53]
[GlenDows:22696] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff59e0f4ab3]
[GlenDows:22696] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff59e1b1c15]
[GlenDows:22696] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff59e5c0303]
[GlenDows:22696] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff59e5c9879]
[GlenDows:22696] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff59e56a628]
[GlenDows:22696] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff59e56dc14]
[GlenDows:22696] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff59e56de99]
[GlenDows:22696] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff5a1961cf3]
[GlenDows:22696] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff5a344a64f]
[GlenDows:22696] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff5a3459895]
[GlenDows:22696] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7ff5acc0b53d]
[GlenDows:22696] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x7a)[0x55f8370ccc2a]
[GlenDows:22696] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff5a3dd8ceb]
[GlenDows:22696] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff5a3ddec63]
[GlenDows:22696] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff5a3de0b03]
[GlenDows:22696] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff5a3de16e7]
[GlenDows:22696] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55f8370c995f]
[GlenDows:22696] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff5a348fd90]
[GlenDows:22696] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff5a348fe40]
[GlenDows:22696] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55f8370c9a55]
[GlenDows:22696] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 13 02:58 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runAugLagStressUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.27e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (0.000103 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.05e-05 sec)
[GlenDows:22703] *** Process received signal ***
[GlenDows:22703] Signal: Floating point exception (8)
[GlenDows:22703] Signal code: Invalid floating point operation (7)
[GlenDows:22703] Failing at address: 0x7fbf5078fc48
[GlenDows:22703] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbf56a0f520]
[GlenDows:22703] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fbf5078fc48]
[GlenDows:22703] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbf5070f88a]
[GlenDows:22703] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbf507afe53]
[GlenDows:22703] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbf504a7ab3]
[GlenDows:22703] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbf50564c15]
[GlenDows:22703] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbf50973303]
[GlenDows:22703] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbf5097c879]
[GlenDows:22703] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbf5091d628]
[GlenDows:22703] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fbf50920c14]
[GlenDows:22703] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbf50920e99]
[GlenDows:22703] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbf54ec8cf3]
[GlenDows:22703] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbf569b164f]
[GlenDows:22703] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fbf569c0895]
[GlenDows:22703] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fbf60770d82]
[GlenDows:22703] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbf60771255]
[GlenDows:22703] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c8575c5f88]
[GlenDows:22703] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbf5733fceb]
[GlenDows:22703] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbf57345c63]
[GlenDows:22703] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fbf57347b03]
[GlenDows:22703] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbf573486e7]
[GlenDows:22703] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55c8575bc74f]
[GlenDows:22703] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbf569f6d90]
[GlenDows:22703] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbf569f6e40]
[GlenDows:22703] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55c8575bc845]
[GlenDows:22703] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 13 02:58 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectrostaticsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runElectrostaticsUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

[GlenDows:22710] *** Process received signal ***
[GlenDows:22710] Signal: Floating point exception (8)
[GlenDows:22710] Signal code: Invalid floating point operation (7)
[GlenDows:22710] Failing at address: 0x7f2838a1bc48
[GlenDows:22710] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f283dae7520]
[GlenDows:22710] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f2838a1bc48]
[GlenDows:22710] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f283899b88a]
[GlenDows:22710] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2838a3be53]
[GlenDows:22710] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2838733ab3]
[GlenDows:22710] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f28387f0c15]
[GlenDows:22710] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2838bff303]
[GlenDows:22710] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2838c08879]
[GlenDows:22710] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2838ba9628]
[GlenDows:22710] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f2838bacc14]
[GlenDows:22710] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2838bace99]
[GlenDows:22710] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f283bfa0cf3]
[GlenDows:22710] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f283da8964f]
[GlenDows:22710] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f283da98895]
[GlenDows:22710] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f284724cd82]
[GlenDows:22710] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f284724d255]
[GlenDows:22710] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5571e1ba7798]
[GlenDows:22710] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f283e417ceb]
[GlenDows:22710] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f283e41dc63]
[GlenDows:22710] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f283e41fb03]
[GlenDows:22710] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f283e4206e7]
[GlenDows:22710] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5571e1ba2a6f]
[GlenDows:22710] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f283daced90]
[GlenDows:22710] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f283dacee40]
[GlenDows:22710] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5571e1ba2b65]
[GlenDows:22710] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 13 02:58 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runElectroelasticUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.6e-06)

Running unit tests ...

[GlenDows:22717] *** Process received signal ***
[GlenDows:22717] Signal: Floating point exception (8)
[GlenDows:22717] Signal code: Invalid floating point operation (7)
[GlenDows:22717] Failing at address: 0x7f411ac72c48
[GlenDows:22717] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f411fd3e520]
[GlenDows:22717] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f411ac72c48]
[GlenDows:22717] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f411abf288a]
[GlenDows:22717] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f411ac92e53]
[GlenDows:22717] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f411a98aab3]
[GlenDows:22717] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f411aa47c15]
[GlenDows:22717] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f411ae56303]
[GlenDows:22717] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f411ae5f879]
[GlenDows:22717] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f411ae00628]
[GlenDows:22717] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f411ae03c14]
[GlenDows:22717] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f411ae03e99]
[GlenDows:22717] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f411e1f7cf3]
[GlenDows:22717] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f411fce064f]
[GlenDows:22717] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f411fcef895]
[GlenDows:22717] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f41294a3d82]
[GlenDows:22717] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f41294a4255]
[GlenDows:22717] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x563e42959ea3]
[GlenDows:22717] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f412066eceb]
[GlenDows:22717] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4120674c63]
[GlenDows:22717] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f4120676b03]
[GlenDows:22717] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f41206776e7]
[GlenDows:22717] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x563e42957f2f]
[GlenDows:22717] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f411fd25d90]
[GlenDows:22717] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f411fd25e40]
[GlenDows:22717] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x563e42958025]
[GlenDows:22717] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 13 02:58 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolutionFunctionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.66e-05)

Running unit tests ...

[GlenDows:22724] *** Process received signal ***
[GlenDows:22724] Signal: Floating point exception (8)
[GlenDows:22724] Signal code: Invalid floating point operation (7)
[GlenDows:22724] Failing at address: 0x7f24fb92fc48
[GlenDows:22724] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f25009fb520]
[GlenDows:22724] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f24fb92fc48]
[GlenDows:22724] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f24fb8af88a]
[GlenDows:22724] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f24fb94fe53]
[GlenDows:22724] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f24fb647ab3]
[GlenDows:22724] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f24fb704c15]
[GlenDows:22724] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f24fbb13303]
[GlenDows:22724] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f24fbb1c879]
[GlenDows:22724] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f24fbabd628]
[GlenDows:22724] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f24fbac0c14]
[GlenDows:22724] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f24fbac0e99]
[GlenDows:22724] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f24feeb4cf3]
[GlenDows:22724] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f250099d64f]
[GlenDows:22724] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f25009ac895]
[GlenDows:22724] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f250a15e53d]
[GlenDows:22724] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55f6118ce562]
[GlenDows:22724] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f250132bceb]
[GlenDows:22724] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2501331c63]
[GlenDows:22724] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f2501333b03]
[GlenDows:22724] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f25013346e7]
[GlenDows:22724] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55f6118cc84f]
[GlenDows:22724] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f25009e2d90]
[GlenDows:22724] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f25009e2e40]
[GlenDows:22724] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55f6118cc945]
[GlenDows:22724] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 13 02:58 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolverInterfaceUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.3e-06)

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
             time for copying A into supernodes:                0.000031 s
             time for numeric factorization:                    0.000158 s
             total time spent:                                  0.000188 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000033 s

TachoSolver: Release
====================
[Passed] (0.00074 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000209 sec)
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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000010 s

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
[Passed] (0.000264 sec)
[GlenDows:22731] *** Process received signal ***
[GlenDows:22731] Signal: Floating point exception (8)
[GlenDows:22731] Signal code: Invalid floating point operation (7)
[GlenDows:22731] Failing at address: 0x7fcafe2a1c48
[GlenDows:22731] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcb03ee5520]
[GlenDows:22731] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fcafe2a1c48]
[GlenDows:22731] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcafe22188a]
[GlenDows:22731] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcafe2c1e53]
[GlenDows:22731] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcafdfb9ab3]
[GlenDows:22731] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcafe076c15]
[GlenDows:22731] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcafe485303]
[GlenDows:22731] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcafe48e879]
[GlenDows:22731] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcafe42f628]
[GlenDows:22731] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fcafe432c14]
[GlenDows:22731] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcafe432e99]
[GlenDows:22731] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcb0239ecf3]
[GlenDows:22731] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcb03e8764f]
[GlenDows:22731] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fcb03e96895]
[GlenDows:22731] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fcb0e28fd82]
[GlenDows:22731] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcb0e290255]
[GlenDows:22731] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5589f094ba56]
[GlenDows:22731] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcb04815ceb]
[GlenDows:22731] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcb0481bc63]
[GlenDows:22731] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fcb0481db03]
[GlenDows:22731] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcb0481e6e7]
[GlenDows:22731] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5589f093dfef]
[GlenDows:22731] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcb03eccd90]
[GlenDows:22731] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcb03ecce40]
[GlenDows:22731] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5589f093e0e5]
[GlenDows:22731] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 13 02:58 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.1e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000304 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (9.77e-05 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (3.9e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.66e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.42e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.34e-05 sec)
[GlenDows:22738] *** Process received signal ***
[GlenDows:22738] Signal: Floating point exception (8)
[GlenDows:22738] Signal code: Invalid floating point operation (7)
[GlenDows:22738] Failing at address: 0x7f5460eeac48
[GlenDows:22738] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f546716a520]
[GlenDows:22738] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f5460eeac48]
[GlenDows:22738] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5460e6a88a]
[GlenDows:22738] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5460f0ae53]
[GlenDows:22738] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5460c02ab3]
[GlenDows:22738] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5460cbfc15]
[GlenDows:22738] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f54610ce303]
[GlenDows:22738] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f54610d7879]
[GlenDows:22738] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5461078628]
[GlenDows:22738] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f546107bc14]
[GlenDows:22738] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f546107be99]
[GlenDows:22738] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5465623cf3]
[GlenDows:22738] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f546710c64f]
[GlenDows:22738] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f546711b895]
[GlenDows:22738] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f5470ecbd82]
[GlenDows:22738] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5470ecc255]
[GlenDows:22738] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557f80516af8]
[GlenDows:22738] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5467a9aceb]
[GlenDows:22738] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5467aa0c63]
[GlenDows:22738] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f5467aa2b03]
[GlenDows:22738] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5467aa36e7]
[GlenDows:22738] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x557f8050de0f]
[GlenDows:22738] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5467151d90]
[GlenDows:22738] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5467151e40]
[GlenDows:22738] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x557f8050df05]
[GlenDows:22738] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 13 02:58 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/MultipointConstraintUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

[GlenDows:22745] *** Process received signal ***
[GlenDows:22745] Signal: Floating point exception (8)
[GlenDows:22745] Signal code: Invalid floating point operation (7)
[GlenDows:22745] Failing at address: 0x7f5702b2ac48
[GlenDows:22745] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5708d1b520]
[GlenDows:22745] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f5702b2ac48]
[GlenDows:22745] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5702aaa88a]
[GlenDows:22745] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5702b4ae53]
[GlenDows:22745] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5702842ab3]
[GlenDows:22745] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f57028ffc15]
[GlenDows:22745] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5702d0e303]
[GlenDows:22745] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5702d17879]
[GlenDows:22745] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5702cb8628]
[GlenDows:22745] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f5702cbbc14]
[GlenDows:22745] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5702cbbe99]
[GlenDows:22745] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f57071d4cf3]
[GlenDows:22745] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5708cbd64f]
[GlenDows:22745] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f5708ccc895]
[GlenDows:22745] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f5712b0bd82]
[GlenDows:22745] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5712b0c255]
[GlenDows:22745] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x56391d3768d5]
[GlenDows:22745] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f570964bceb]
[GlenDows:22745] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5709651c63]
[GlenDows:22745] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f5709653b03]
[GlenDows:22745] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f57096546e7]
[GlenDows:22745] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x56391d372daf]
[GlenDows:22745] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5708d02d90]
[GlenDows:22745] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5708d02e40]
[GlenDows:22745] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x56391d372ea5]
[GlenDows:22745] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 13 02:58 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000102 s
             total time spent:                                  0.000131 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000063 s
             total time spent:                                  0.000067 s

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
[Passed] (0.00712 sec)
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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000013 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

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
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00981 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000032 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.791043e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.389128e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.503171e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.582146e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.750037e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.476866e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.233912e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.334933e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.161781e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.791145e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.625812e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
[Passed] (0.0223 sec)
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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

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
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00458 sec)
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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00432 sec)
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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.472785e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000022 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.363718e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.522592e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.861990e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.365730e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.342701e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.325497e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.368528e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.377097e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.322539e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.860810e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.635734e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.653943e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.192702e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.226546e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.762207e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.504779e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.981563e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468886e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.027662e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.064071e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000004 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.323833e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.663908e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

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
[Passed] (0.0219 sec)

Total Time: 0.0703 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 13 02:58 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.9e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.01e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.13e-05 sec)
[GlenDows:22759] *** Process received signal ***
[GlenDows:22759] Signal: Floating point exception (8)
[GlenDows:22759] Signal code: Invalid floating point operation (7)
[GlenDows:22759] Failing at address: 0x7fb0d7f77c48
[GlenDows:22759] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb0dd043520]
[GlenDows:22759] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fb0d7f77c48]
[GlenDows:22759] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb0d7ef788a]
[GlenDows:22759] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb0d7f97e53]
[GlenDows:22759] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb0d7c8fab3]
[GlenDows:22759] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb0d7d4cc15]
[GlenDows:22759] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb0d815b303]
[GlenDows:22759] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb0d8164879]
[GlenDows:22759] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb0d8105628]
[GlenDows:22759] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fb0d8108c14]
[GlenDows:22759] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb0d8108e99]
[GlenDows:22759] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb0db4fccf3]
[GlenDows:22759] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb0dcfe564f]
[GlenDows:22759] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fb0dcff4895]
[GlenDows:22759] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fb0e67a8d82]
[GlenDows:22759] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb0e67a9255]
[GlenDows:22759] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55b5725fb59b]
[GlenDows:22759] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb0dd973ceb]
[GlenDows:22759] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb0dd979c63]
[GlenDows:22759] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fb0dd97bb03]
[GlenDows:22759] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb0dd97c6e7]
[GlenDows:22759] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55b5725eb34f]
[GlenDows:22759] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb0dd02ad90]
[GlenDows:22759] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb0dd02ae40]
[GlenDows:22759] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55b5725eb445]
[GlenDows:22759] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 13 02:58 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

[GlenDows:22766] *** Process received signal ***
[GlenDows:22766] Signal: Floating point exception (8)
[GlenDows:22766] Signal code: Invalid floating point operation (7)
[GlenDows:22766] Failing at address: 0x7f969d394c48
[GlenDows:22766] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f96a2460520]
[GlenDows:22766] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f969d394c48]
[GlenDows:22766] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f969d31488a]
[GlenDows:22766] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f969d3b4e53]
[GlenDows:22766] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f969d0acab3]
[GlenDows:22766] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f969d169c15]
[GlenDows:22766] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f969d578303]
[GlenDows:22766] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f969d581879]
[GlenDows:22766] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f969d522628]
[GlenDows:22766] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f969d525c14]
[GlenDows:22766] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f969d525e99]
[GlenDows:22766] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7f96a0919cf3]
[GlenDows:22766] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f96a240264f]
[GlenDows:22766] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f96a2411895]
[GlenDows:22766] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f96abbc5d82]
[GlenDows:22766] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f96abbc6255]
[GlenDows:22766] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5583a2f73ca8]
[GlenDows:22766] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f96a2d90ceb]
[GlenDows:22766] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f96a2d96c63]
[GlenDows:22766] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f96a2d98b03]
[GlenDows:22766] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f96a2d996e7]
[GlenDows:22766] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5583a2f56c4f]
[GlenDows:22766] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f96a2447d90]
[GlenDows:22766] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f96a2447e40]
[GlenDows:22766] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5583a2f56d45]
[GlenDows:22766] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 13 02:58 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/HelmholtzFilterUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

[GlenDows:22773] *** Process received signal ***
[GlenDows:22773] Signal: Floating point exception (8)
[GlenDows:22773] Signal code: Invalid floating point operation (7)
[GlenDows:22773] Failing at address: 0x7fca03f0ec48
[GlenDows:22773] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fca0a18e520]
[GlenDows:22773] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fca03f0ec48]
[GlenDows:22773] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fca03e8e88a]
[GlenDows:22773] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fca03f2ee53]
[GlenDows:22773] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fca03c26ab3]
[GlenDows:22773] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fca03ce3c15]
[GlenDows:22773] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fca040f2303]
[GlenDows:22773] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fca040fb879]
[GlenDows:22773] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fca0409c628]
[GlenDows:22773] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fca0409fc14]
[GlenDows:22773] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fca0409fe99]
[GlenDows:22773] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libexodus.so.14(ex_create_int+0x83)[0x7fca08647cf3]
[GlenDows:22773] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fca0a13064f]
[GlenDows:22773] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fca0a13f895]
[GlenDows:22773] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fca13eefd82]
[GlenDows:22773] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fca13ef0255]
[GlenDows:22773] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5606363f35c3]
[GlenDows:22773] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fca0aabeceb]
[GlenDows:22773] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fca0aac4c63]
[GlenDows:22773] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fca0aac6b03]
[GlenDows:22773] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-teqwn3xhxi5upenmn5d35ouir332gwqu/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fca0aac76e7]
[GlenDows:22773] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5606363eabef]
[GlenDows:22773] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fca0a175d90]
[GlenDows:22773] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fca0a175e40]
[GlenDows:22773] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5606363eace5]
[GlenDows:22773] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 13 02:58 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/TachoSolverUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runTachoSolverUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.2e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 4.29e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.5e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000168 s
             total time spent:                                  0.000184 s

ExternalInterface:: factorize time 0.000219
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000040 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.0002744
tacho:: relative error = 7.00135e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000004 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.0004189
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

ExternalInterface:: analyze time 8.8e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000096 s
             total time spent:                                  0.000098 s

ExternalInterface:: factorize time 0.0001269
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

tacho:: solve time (10) = 0.000336
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000009 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.0002969
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00216 sec)

Total Time: 0.00227 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 13 02:58 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/MeshMapUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests
"runMeshMapUnitTests" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.7e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0107 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00843 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00314 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00165 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00673 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (7.23e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.22e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00414 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00451 sec)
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
 [FAILED]  (0.00194 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00445 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00464 sec)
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
        = rel_err(1, -nan) = nan
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -nan) = nan
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -nan) = nan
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
        = rel_err(1, -nan) = nan
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -nan) = nan
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -nan) = nan
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00196 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00441 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.232 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.71 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 9.01 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[63280,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  11.18 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 13 02:58 MST
"runMeshMapUnitTests" time elapsed: 00:00:11
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-ktv5xxc/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 13 02:58 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (9e-06 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (6e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (3e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (6e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (2e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (2e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (1e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (1e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (4e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (2e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (5e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (5.8e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (1.6e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (1.2e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (3e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (1.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (9e-06 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (2.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1e-05 sec)

Total Time: 0.000328 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 13 02:58 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 13 02:58 MST
