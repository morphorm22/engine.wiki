Start testing: Dec 06 05:32 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoMathHelpersUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 06 05:32 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

[GlenDows:913483] *** Process received signal ***
[GlenDows:913483] Signal: Floating point exception (8)
[GlenDows:913483] Signal code: Invalid floating point operation (7)
[GlenDows:913483] Failing at address: 0x7fa71b12fc48
[GlenDows:913483] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa7201f9520]
[GlenDows:913483] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fa71b12fc48]
[GlenDows:913483] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa71b0af88a]
[GlenDows:913483] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa71b14fe53]
[GlenDows:913483] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa71ae47ab3]
[GlenDows:913483] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa71af04c15]
[GlenDows:913483] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa71b313303]
[GlenDows:913483] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa71b31c879]
[GlenDows:913483] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa71b2bd628]
[GlenDows:913483] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fa71b2c0c14]
[GlenDows:913483] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa71b2c0e99]
[GlenDows:913483] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa71e6b2cf3]
[GlenDows:913483] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa72019b64f]
[GlenDows:913483] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fa7201aa895]
[GlenDows:913483] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fa72995ed82]
[GlenDows:913483] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa72995f255]
[GlenDows:913483] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoMathHelpersUnitTests(+0x68f6f)[0x559ca9ff0f6f]
[GlenDows:913483] [17] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x559ca9ff278d]
[GlenDows:913483] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa720b29ceb]
[GlenDows:913483] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa720b2fc63]
[GlenDows:913483] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fa720b31b03]
[GlenDows:913483] [21] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa720b326e7]
[GlenDows:913483] [22] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x559ca9fc8b8f]
[GlenDows:913483] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa7201e0d90]
[GlenDows:913483] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa7201e0e40]
[GlenDows:913483] [25] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x559ca9fc8c85]
[GlenDows:913483] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 06 05:32 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BLASUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runBLASUnitTests" start time: Dec 06 05:32 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.52e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.13e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000106 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.7e-06 sec)
[GlenDows:913490] *** Process received signal ***
[GlenDows:913490] Signal: Floating point exception (8)
[GlenDows:913490] Signal code: Invalid floating point operation (7)
[GlenDows:913490] Failing at address: 0x7f3185632c48
[GlenDows:913490] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3194ad5520]
[GlenDows:913490] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f3185632c48]
[GlenDows:913490] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f31855b288a]
[GlenDows:913490] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3185652e53]
[GlenDows:913490] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f318534aab3]
[GlenDows:913490] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3185407c15]
[GlenDows:913490] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3185816303]
[GlenDows:913490] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f318581f879]
[GlenDows:913490] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f31857c0628]
[GlenDows:913490] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f31857c3c14]
[GlenDows:913490] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f31857c3e99]
[GlenDows:913490] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3188d5fcf3]
[GlenDows:913490] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f318c28e64f]
[GlenDows:913490] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f318c29d895]
[GlenDows:913490] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f3195a33d82]
[GlenDows:913490] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3195a34255]
[GlenDows:913490] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x563a7d582c98]
[GlenDows:913490] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3195405ceb]
[GlenDows:913490] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f319540bc63]
[GlenDows:913490] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f319540db03]
[GlenDows:913490] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f319540e6e7]
[GlenDows:913490] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BLASUnitTests(main+0x4f)[0x563a7d5809af]
[GlenDows:913490] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3194abcd90]
[GlenDows:913490] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3194abce40]
[GlenDows:913490] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BLASUnitTests(_start+0x25)[0x563a7d580aa5]
[GlenDows:913490] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 06 05:33 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroThermalUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runElectroThermalUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

[GlenDows:913497] *** Process received signal ***
[GlenDows:913497] Signal: Floating point exception (8)
[GlenDows:913497] Signal code: Invalid floating point operation (7)
[GlenDows:913497] Failing at address: 0x7f5cf1ef2c48
[GlenDows:913497] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5cf6fbc520]
[GlenDows:913497] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f5cf1ef2c48]
[GlenDows:913497] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5cf1e7288a]
[GlenDows:913497] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5cf1f12e53]
[GlenDows:913497] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5cf1c0aab3]
[GlenDows:913497] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5cf1cc7c15]
[GlenDows:913497] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5cf20d6303]
[GlenDows:913497] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5cf20df879]
[GlenDows:913497] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5cf2080628]
[GlenDows:913497] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f5cf2083c14]
[GlenDows:913497] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5cf2083e99]
[GlenDows:913497] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5cf5475cf3]
[GlenDows:913497] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5cf6f5e64f]
[GlenDows:913497] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f5cf6f6d895]
[GlenDows:913497] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f5d00721d82]
[GlenDows:913497] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5d00722255]
[GlenDows:913497] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55f4ca2fb6f2]
[GlenDows:913497] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5cf78ecceb]
[GlenDows:913497] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5cf78f2c63]
[GlenDows:913497] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f5cf78f4b03]
[GlenDows:913497] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5cf78f56e7]
[GlenDows:913497] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55f4ca2f943f]
[GlenDows:913497] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5cf6fa3d90]
[GlenDows:913497] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5cf6fa3e40]
[GlenDows:913497] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55f4ca2f9535]
[GlenDows:913497] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 06 05:33 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/EllipticNitscheUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.6e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000261 sec)
[GlenDows:913504] *** Process received signal ***
[GlenDows:913504] Signal: Floating point exception (8)
[GlenDows:913504] Signal code: Invalid floating point operation (7)
[GlenDows:913504] Failing at address: 0x7fe0ab10cc48
[GlenDows:913504] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe0b01d6520]
[GlenDows:913504] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fe0ab10cc48]
[GlenDows:913504] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe0ab08c88a]
[GlenDows:913504] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe0ab12ce53]
[GlenDows:913504] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe0aae24ab3]
[GlenDows:913504] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe0aaee1c15]
[GlenDows:913504] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe0ab2f0303]
[GlenDows:913504] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe0ab2f9879]
[GlenDows:913504] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe0ab29a628]
[GlenDows:913504] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fe0ab29dc14]
[GlenDows:913504] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe0ab29de99]
[GlenDows:913504] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe0ae68fcf3]
[GlenDows:913504] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe0b017864f]
[GlenDows:913504] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fe0b0187895]
[GlenDows:913504] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fe0b993bd82]
[GlenDows:913504] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe0b993c255]
[GlenDows:913504] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x564dd7a15d2e]
[GlenDows:913504] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe0b0b06ceb]
[GlenDows:913504] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe0b0b0cc63]
[GlenDows:913504] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fe0b0b0eb03]
[GlenDows:913504] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe0b0b0f6e7]
[GlenDows:913504] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x564dd7a1196f]
[GlenDows:913504] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe0b01bdd90]
[GlenDows:913504] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe0b01bde40]
[GlenDows:913504] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x564dd7a11a65]
[GlenDows:913504] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 06 05:33 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/LinearMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.9e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000138 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000125 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.67e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (0.000131 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.32e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.23e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.68e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (7.4e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.62e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.29e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.59e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000206 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.16e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.4e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.46e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.84e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (7.69e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.71e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.79e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.38e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (8.6e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.54e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (9.21e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.12e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (8.64e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.5e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (7.27e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.87e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (5.98e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (5.94e-05 sec)

Total Time: 0.00313 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 06 05:33 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000222 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.33e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000132 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00101 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000108 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000982 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (9.65e-05 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000256 sec)

Total Time: 0.00321 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 06 05:33 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/MaterialBasisUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runMaterialBasisUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000281 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000136 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000109 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000102 sec)

Total Time: 0.000809 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 06 05:33 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ReadDataUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runReadDataUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (7.1e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (3.5e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.31e-05 sec)
[GlenDows:913532] *** Process received signal ***
[GlenDows:913532] Signal: Floating point exception (8)
[GlenDows:913532] Signal code: Invalid floating point operation (7)
[GlenDows:913532] Failing at address: 0x7f2d36f93c48
[GlenDows:913532] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2d3c183520]
[GlenDows:913532] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f2d36f93c48]
[GlenDows:913532] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2d36f1388a]
[GlenDows:913532] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2d36fb3e53]
[GlenDows:913532] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2d36cabab3]
[GlenDows:913532] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2d36d68c15]
[GlenDows:913532] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2d37177303]
[GlenDows:913532] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2d37180879]
[GlenDows:913532] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2d37121628]
[GlenDows:913532] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f2d37124c14]
[GlenDows:913532] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2d37124e99]
[GlenDows:913532] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2d3a63ccf3]
[GlenDows:913532] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2d3c12564f]
[GlenDows:913532] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f2d3c134895]
[GlenDows:913532] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f2d457c2d82]
[GlenDows:913532] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2d457c3255]
[GlenDows:913532] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55cbb2eaba57]
[GlenDows:913532] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2d3cab3ceb]
[GlenDows:913532] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2d3cab9c63]
[GlenDows:913532] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f2d3cabbb03]
[GlenDows:913532] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2d3cabc6e7]
[GlenDows:913532] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ReadDataUnitTests(main+0x4f)[0x55cbb2ea757f]
[GlenDows:913532] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2d3c16ad90]
[GlenDows:913532] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2d3c16ae40]
[GlenDows:913532] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ReadDataUnitTests(_start+0x25)[0x55cbb2ea7675]
[GlenDows:913532] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 06 05:33 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoSpatialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.9e-06)

Running unit tests ...

[GlenDows:913539] *** Process received signal ***
[GlenDows:913539] Signal: Floating point exception (8)
[GlenDows:913539] Signal code: Invalid floating point operation (7)
[GlenDows:913539] Failing at address: 0x7fd7e48b8c48
[GlenDows:913539] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd7e9982520]
[GlenDows:913539] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fd7e48b8c48]
[GlenDows:913539] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd7e483888a]
[GlenDows:913539] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd7e48d8e53]
[GlenDows:913539] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd7e45d0ab3]
[GlenDows:913539] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd7e468dc15]
[GlenDows:913539] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd7e4a9c303]
[GlenDows:913539] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd7e4aa5879]
[GlenDows:913539] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd7e4a46628]
[GlenDows:913539] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fd7e4a49c14]
[GlenDows:913539] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd7e4a49e99]
[GlenDows:913539] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd7e7e3bcf3]
[GlenDows:913539] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd7e992464f]
[GlenDows:913539] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fd7e9933895]
[GlenDows:913539] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fd7f30e7d82]
[GlenDows:913539] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd7f30e8255]
[GlenDows:913539] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55a6ad7dab22]
[GlenDows:913539] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd7ea2b2ceb]
[GlenDows:913539] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd7ea2b8c63]
[GlenDows:913539] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fd7ea2bab03]
[GlenDows:913539] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd7ea2bb6e7]
[GlenDows:913539] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55a6ad7d83bf]
[GlenDows:913539] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd7e9969d90]
[GlenDows:913539] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd7e9969e40]
[GlenDows:913539] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55a6ad7d84b5]
[GlenDows:913539] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 06 05:33 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElementUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runElementUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.1e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.6e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.7e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.34e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.12e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.1e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.4e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.4e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.8e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.4e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (5e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.96e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.8e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000143 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000155 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.6e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.5e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.8e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.4e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.8e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000168 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (4.94e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.23e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.1e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.4e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.6e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.4e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.9e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.03e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.1e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (9.5e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.7e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.3e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.91e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.37e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.3e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.17e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.4e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.2e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.6e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.3e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (9.3e-05 sec)
[GlenDows:913546] *** Process received signal ***
[GlenDows:913546] Signal: Floating point exception (8)
[GlenDows:913546] Signal code: Invalid floating point operation (7)
[GlenDows:913546] Failing at address: 0x7f15cde5ec48
[GlenDows:913546] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f15dc02b520]
[GlenDows:913546] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f15cde5ec48]
[GlenDows:913546] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f15cddde88a]
[GlenDows:913546] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f15cde7ee53]
[GlenDows:913546] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f15cdb76ab3]
[GlenDows:913546] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f15cdc33c15]
[GlenDows:913546] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f15ce042303]
[GlenDows:913546] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f15ce04b879]
[GlenDows:913546] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f15cdfec628]
[GlenDows:913546] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f15cdfefc14]
[GlenDows:913546] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f15cdfefe99]
[GlenDows:913546] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f15d1578cf3]
[GlenDows:913546] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f15d37e464f]
[GlenDows:913546] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f15d37f3895]
[GlenDows:913546] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f15dcab3d82]
[GlenDows:913546] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f15dcab4255]
[GlenDows:913546] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ef186be348]
[GlenDows:913546] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f15dc95bceb]
[GlenDows:913546] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f15dc961c63]
[GlenDows:913546] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f15dc963b03]
[GlenDows:913546] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f15dc9646e7]
[GlenDows:913546] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElementUnitTests(main+0x4f)[0x55ef18693e6f]
[GlenDows:913546] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f15dc012d90]
[GlenDows:913546] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f15dc012e40]
[GlenDows:913546] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElementUnitTests(_start+0x25)[0x55ef18693f65]
[GlenDows:913546] *** End of error message ***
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
"runElementUnitTests" end time: Dec 06 05:33 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/PlatoMathTypesUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000265 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.15e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (2.16e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (2.65e-05 sec)

Total Time: 0.000616 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 06 05:33 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/TensorNormUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runTensorNormUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.8e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000224 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (6e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (4.86e-05 sec)

Total Time: 0.000543 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.10 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 06 05:33 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.6e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.6e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.6e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (2.04e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.2e-06 sec)

Total Time: 0.000218 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.15 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 06 05:33 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runThermostaticUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000209 sec)
[GlenDows:913574] *** Process received signal ***
[GlenDows:913574] Signal: Floating point exception (8)
[GlenDows:913574] Signal code: Invalid floating point operation (7)
[GlenDows:913574] Failing at address: 0x7fd449803c48
[GlenDows:913574] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd44e8cd520]
[GlenDows:913574] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fd449803c48]
[GlenDows:913574] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd44978388a]
[GlenDows:913574] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd449823e53]
[GlenDows:913574] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd44951bab3]
[GlenDows:913574] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd4495d8c15]
[GlenDows:913574] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd4499e7303]
[GlenDows:913574] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd4499f0879]
[GlenDows:913574] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd449991628]
[GlenDows:913574] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fd449994c14]
[GlenDows:913574] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd449994e99]
[GlenDows:913574] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd44cd86cf3]
[GlenDows:913574] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd44e86f64f]
[GlenDows:913574] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fd44e87e895]
[GlenDows:913574] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fd458032d82]
[GlenDows:913574] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd458033255]
[GlenDows:913574] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5641cfae88e8]
[GlenDows:913574] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd44f1fdceb]
[GlenDows:913574] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd44f203c63]
[GlenDows:913574] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fd44f205b03]
[GlenDows:913574] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd44f2066e7]
[GlenDows:913574] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5641cfad82af]
[GlenDows:913574] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd44e8b4d90]
[GlenDows:913574] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd44e8b4e40]
[GlenDows:913574] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5641cfad83a5]
[GlenDows:913574] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 06 05:33 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runElastostaticUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.4e-06)

Running unit tests ...

[GlenDows:913581] *** Process received signal ***
[GlenDows:913581] Signal: Floating point exception (8)
[GlenDows:913581] Signal code: Invalid floating point operation (7)
[GlenDows:913581] Failing at address: 0x7ff282040c48
[GlenDows:913581] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff28710a520]
[GlenDows:913581] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff282040c48]
[GlenDows:913581] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff281fc088a]
[GlenDows:913581] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff282060e53]
[GlenDows:913581] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff281d58ab3]
[GlenDows:913581] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff281e15c15]
[GlenDows:913581] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff282224303]
[GlenDows:913581] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff28222d879]
[GlenDows:913581] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff2821ce628]
[GlenDows:913581] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff2821d1c14]
[GlenDows:913581] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff2821d1e99]
[GlenDows:913581] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff2855c3cf3]
[GlenDows:913581] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff2870ac64f]
[GlenDows:913581] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff2870bb895]
[GlenDows:913581] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7ff29086fd82]
[GlenDows:913581] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff290870255]
[GlenDows:913581] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5625e07c6483]
[GlenDows:913581] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff287a3aceb]
[GlenDows:913581] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff287a40c63]
[GlenDows:913581] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff287a42b03]
[GlenDows:913581] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff287a436e7]
[GlenDows:913581] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticUnitTests(main+0x4f)[0x5625e07b630f]
[GlenDows:913581] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff2870f1d90]
[GlenDows:913581] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff2870f1e40]
[GlenDows:913581] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticUnitTests(_start+0x25)[0x5625e07b6405]
[GlenDows:913581] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 06 05:33 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/Elastic_Tet10UnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[GlenDows:913588] *** Process received signal ***
[GlenDows:913588] Signal: Floating point exception (8)
[GlenDows:913588] Signal code: Invalid floating point operation (7)
[GlenDows:913588] Failing at address: 0x7f7f39380c48
[GlenDows:913588] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7f3e44a520]
[GlenDows:913588] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f7f39380c48]
[GlenDows:913588] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7f3930088a]
[GlenDows:913588] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7f393a0e53]
[GlenDows:913588] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7f39098ab3]
[GlenDows:913588] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7f39155c15]
[GlenDows:913588] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7f39564303]
[GlenDows:913588] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7f3956d879]
[GlenDows:913588] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7f3950e628]
[GlenDows:913588] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f7f39511c14]
[GlenDows:913588] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7f39511e99]
[GlenDows:913588] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7f3c903cf3]
[GlenDows:913588] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7f3e3ec64f]
[GlenDows:913588] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f7f3e3fb895]
[GlenDows:913588] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f7f47bafd82]
[GlenDows:913588] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7f47bb0255]
[GlenDows:913588] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5616d4391973]
[GlenDows:913588] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7f3ed7aceb]
[GlenDows:913588] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7f3ed80c63]
[GlenDows:913588] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f7f3ed82b03]
[GlenDows:913588] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7f3ed836e7]
[GlenDows:913588] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5616d437cbcf]
[GlenDows:913588] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7f3e431d90]
[GlenDows:913588] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7f3e431e40]
[GlenDows:913588] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5616d437ccc5]
[GlenDows:913588] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 06 05:33 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runThermoelasticUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

[GlenDows:913595] *** Process received signal ***
[GlenDows:913595] Signal: Floating point exception (8)
[GlenDows:913595] Signal code: Invalid floating point operation (7)
[GlenDows:913595] Failing at address: 0x7f8fdec0bc48
[GlenDows:913595] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8fe3cd5520]
[GlenDows:913595] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f8fdec0bc48]
[GlenDows:913595] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8fdeb8b88a]
[GlenDows:913595] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8fdec2be53]
[GlenDows:913595] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8fde923ab3]
[GlenDows:913595] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8fde9e0c15]
[GlenDows:913595] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8fdedef303]
[GlenDows:913595] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8fdedf8879]
[GlenDows:913595] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8fded99628]
[GlenDows:913595] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f8fded9cc14]
[GlenDows:913595] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8fded9ce99]
[GlenDows:913595] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8fe218ecf3]
[GlenDows:913595] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8fe3c7764f]
[GlenDows:913595] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f8fe3c86895]
[GlenDows:913595] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f8fed43853d]
[GlenDows:913595] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x7a)[0x55d659d87c2a]
[GlenDows:913595] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8fe4605ceb]
[GlenDows:913595] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8fe460bc63]
[GlenDows:913595] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f8fe460db03]
[GlenDows:913595] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8fe460e6e7]
[GlenDows:913595] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55d659d8495f]
[GlenDows:913595] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8fe3cbcd90]
[GlenDows:913595] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8fe3cbce40]
[GlenDows:913595] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55d659d84a55]
[GlenDows:913595] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 06 05:33 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runAugLagStressUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.1e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (3.61e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (4.43e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.78e-05 sec)
[GlenDows:913602] *** Process received signal ***
[GlenDows:913602] Signal: Floating point exception (8)
[GlenDows:913602] Signal code: Invalid floating point operation (7)
[GlenDows:913602] Failing at address: 0x7fbfd14fbc48
[GlenDows:913602] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbfd7779520]
[GlenDows:913602] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fbfd14fbc48]
[GlenDows:913602] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbfd147b88a]
[GlenDows:913602] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbfd151be53]
[GlenDows:913602] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbfd1213ab3]
[GlenDows:913602] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbfd12d0c15]
[GlenDows:913602] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbfd16df303]
[GlenDows:913602] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbfd16e8879]
[GlenDows:913602] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbfd1689628]
[GlenDows:913602] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fbfd168cc14]
[GlenDows:913602] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbfd168ce99]
[GlenDows:913602] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbfd5c32cf3]
[GlenDows:913602] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbfd771b64f]
[GlenDows:913602] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fbfd772a895]
[GlenDows:913602] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fbfe14dad82]
[GlenDows:913602] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbfe14db255]
[GlenDows:913602] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55a2f460bf88]
[GlenDows:913602] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbfd80a9ceb]
[GlenDows:913602] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbfd80afc63]
[GlenDows:913602] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fbfd80b1b03]
[GlenDows:913602] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbfd80b26e7]
[GlenDows:913602] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55a2f460274f]
[GlenDows:913602] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbfd7760d90]
[GlenDows:913602] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbfd7760e40]
[GlenDows:913602] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55a2f4602845]
[GlenDows:913602] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 06 05:33 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectrostaticsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runElectrostaticsUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[GlenDows:913609] *** Process received signal ***
[GlenDows:913609] Signal: Floating point exception (8)
[GlenDows:913609] Signal code: Invalid floating point operation (7)
[GlenDows:913609] Failing at address: 0x7f7c16a24c48
[GlenDows:913609] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7c1baee520]
[GlenDows:913609] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f7c16a24c48]
[GlenDows:913609] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7c169a488a]
[GlenDows:913609] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7c16a44e53]
[GlenDows:913609] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7c1673cab3]
[GlenDows:913609] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7c167f9c15]
[GlenDows:913609] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7c16c08303]
[GlenDows:913609] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7c16c11879]
[GlenDows:913609] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7c16bb2628]
[GlenDows:913609] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f7c16bb5c14]
[GlenDows:913609] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7c16bb5e99]
[GlenDows:913609] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7c19fa7cf3]
[GlenDows:913609] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7c1ba9064f]
[GlenDows:913609] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f7c1ba9f895]
[GlenDows:913609] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f7c25253d82]
[GlenDows:913609] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7c25254255]
[GlenDows:913609] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56035e3c8798]
[GlenDows:913609] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7c1c41eceb]
[GlenDows:913609] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7c1c424c63]
[GlenDows:913609] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f7c1c426b03]
[GlenDows:913609] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7c1c4276e7]
[GlenDows:913609] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56035e3c3a6f]
[GlenDows:913609] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7c1bad5d90]
[GlenDows:913609] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7c1bad5e40]
[GlenDows:913609] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56035e3c3b65]
[GlenDows:913609] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 06 05:33 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runElectroelasticUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9e-07)

Running unit tests ...

[GlenDows:913616] *** Process received signal ***
[GlenDows:913616] Signal: Floating point exception (8)
[GlenDows:913616] Signal code: Invalid floating point operation (7)
[GlenDows:913616] Failing at address: 0x7f50ff232c48
[GlenDows:913616] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f51042fc520]
[GlenDows:913616] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f50ff232c48]
[GlenDows:913616] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f50ff1b288a]
[GlenDows:913616] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f50ff252e53]
[GlenDows:913616] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f50fef4aab3]
[GlenDows:913616] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f50ff007c15]
[GlenDows:913616] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f50ff416303]
[GlenDows:913616] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f50ff41f879]
[GlenDows:913616] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f50ff3c0628]
[GlenDows:913616] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f50ff3c3c14]
[GlenDows:913616] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f50ff3c3e99]
[GlenDows:913616] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f51027b5cf3]
[GlenDows:913616] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f510429e64f]
[GlenDows:913616] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f51042ad895]
[GlenDows:913616] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f510da61d82]
[GlenDows:913616] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f510da62255]
[GlenDows:913616] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x555a3fd54ea3]
[GlenDows:913616] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5104c2cceb]
[GlenDows:913616] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5104c32c63]
[GlenDows:913616] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f5104c34b03]
[GlenDows:913616] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5104c356e7]
[GlenDows:913616] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x555a3fd52f2f]
[GlenDows:913616] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f51042e3d90]
[GlenDows:913616] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f51042e3e40]
[GlenDows:913616] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x555a3fd53025]
[GlenDows:913616] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 06 05:33 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolutionFunctionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

[GlenDows:913623] *** Process received signal ***
[GlenDows:913623] Signal: Floating point exception (8)
[GlenDows:913623] Signal code: Invalid floating point operation (7)
[GlenDows:913623] Failing at address: 0x7f6d13e86c48
[GlenDows:913623] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6d18f50520]
[GlenDows:913623] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f6d13e86c48]
[GlenDows:913623] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6d13e0688a]
[GlenDows:913623] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6d13ea6e53]
[GlenDows:913623] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6d13b9eab3]
[GlenDows:913623] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6d13c5bc15]
[GlenDows:913623] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6d1406a303]
[GlenDows:913623] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6d14073879]
[GlenDows:913623] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6d14014628]
[GlenDows:913623] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f6d14017c14]
[GlenDows:913623] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6d14017e99]
[GlenDows:913623] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6d17409cf3]
[GlenDows:913623] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6d18ef264f]
[GlenDows:913623] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f6d18f01895]
[GlenDows:913623] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f6d226b353d]
[GlenDows:913623] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5558ac8f6562]
[GlenDows:913623] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6d19880ceb]
[GlenDows:913623] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6d19886c63]
[GlenDows:913623] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f6d19888b03]
[GlenDows:913623] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6d198896e7]
[GlenDows:913623] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5558ac8f484f]
[GlenDows:913623] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6d18f37d90]
[GlenDows:913623] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6d18f37e40]
[GlenDows:913623] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5558ac8f4945]
[GlenDows:913623] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 06 05:33 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolverInterfaceUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.4e-06)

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
             time for numeric factorization:                    0.000177 s
             total time spent:                                  0.000208 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000040 s

TachoSolver: Release
====================
[Passed] (0.000896 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000198 sec)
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
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000003 s
             total time spent:                                  0.000009 s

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
[Passed] (0.000273 sec)
[GlenDows:913630] *** Process received signal ***
[GlenDows:913630] Signal: Floating point exception (8)
[GlenDows:913630] Signal code: Invalid floating point operation (7)
[GlenDows:913630] Failing at address: 0x7ff051d77c48
[GlenDows:913630] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff0579b9520]
[GlenDows:913630] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff051d77c48]
[GlenDows:913630] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff051cf788a]
[GlenDows:913630] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff051d97e53]
[GlenDows:913630] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff051a8fab3]
[GlenDows:913630] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff051b4cc15]
[GlenDows:913630] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff051f5b303]
[GlenDows:913630] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff051f64879]
[GlenDows:913630] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff051f05628]
[GlenDows:913630] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff051f08c14]
[GlenDows:913630] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff051f08e99]
[GlenDows:913630] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff055e72cf3]
[GlenDows:913630] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff05795b64f]
[GlenDows:913630] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff05796a895]
[GlenDows:913630] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7ff061d63d82]
[GlenDows:913630] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff061d64255]
[GlenDows:913630] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55954429ba56]
[GlenDows:913630] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff0582e9ceb]
[GlenDows:913630] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff0582efc63]
[GlenDows:913630] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff0582f1b03]
[GlenDows:913630] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff0582f26e7]
[GlenDows:913630] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55954428dfef]
[GlenDows:913630] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff0579a0d90]
[GlenDows:913630] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff0579a0e40]
[GlenDows:913630] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55954428e0e5]
[GlenDows:913630] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 06 05:33 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000247 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (8.44e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00016 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (7.1e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.73e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.4e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.35e-05 sec)
[GlenDows:913637] *** Process received signal ***
[GlenDows:913637] Signal: Floating point exception (8)
[GlenDows:913637] Signal code: Invalid floating point operation (7)
[GlenDows:913637] Failing at address: 0x7fa26fc8cc48
[GlenDows:913637] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa275f0a520]
[GlenDows:913637] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fa26fc8cc48]
[GlenDows:913637] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa26fc0c88a]
[GlenDows:913637] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa26fcace53]
[GlenDows:913637] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa26f9a4ab3]
[GlenDows:913637] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa26fa61c15]
[GlenDows:913637] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa26fe70303]
[GlenDows:913637] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa26fe79879]
[GlenDows:913637] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa26fe1a628]
[GlenDows:913637] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fa26fe1dc14]
[GlenDows:913637] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa26fe1de99]
[GlenDows:913637] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa2743c3cf3]
[GlenDows:913637] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa275eac64f]
[GlenDows:913637] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fa275ebb895]
[GlenDows:913637] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fa27fc6bd82]
[GlenDows:913637] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa27fc6c255]
[GlenDows:913637] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56287ec4faf8]
[GlenDows:913637] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa27683aceb]
[GlenDows:913637] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa276840c63]
[GlenDows:913637] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fa276842b03]
[GlenDows:913637] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa2768436e7]
[GlenDows:913637] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x56287ec46e0f]
[GlenDows:913637] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa275ef1d90]
[GlenDows:913637] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa275ef1e40]
[GlenDows:913637] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x56287ec46f05]
[GlenDows:913637] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 06 05:33 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/MultipointConstraintUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.6e-06)

Running unit tests ...

[GlenDows:913644] *** Process received signal ***
[GlenDows:913644] Signal: Floating point exception (8)
[GlenDows:913644] Signal code: Invalid floating point operation (7)
[GlenDows:913644] Failing at address: 0x7f99473b5c48
[GlenDows:913644] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f994d5a4520]
[GlenDows:913644] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f99473b5c48]
[GlenDows:913644] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f994733588a]
[GlenDows:913644] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f99473d5e53]
[GlenDows:913644] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f99470cdab3]
[GlenDows:913644] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f994718ac15]
[GlenDows:913644] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9947599303]
[GlenDows:913644] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f99475a2879]
[GlenDows:913644] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9947543628]
[GlenDows:913644] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f9947546c14]
[GlenDows:913644] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9947546e99]
[GlenDows:913644] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f994ba5dcf3]
[GlenDows:913644] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f994d54664f]
[GlenDows:913644] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f994d555895]
[GlenDows:913644] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f9957394d82]
[GlenDows:913644] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9957395255]
[GlenDows:913644] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x5584f71168d5]
[GlenDows:913644] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f994ded4ceb]
[GlenDows:913644] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f994dedac63]
[GlenDows:913644] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f994dedcb03]
[GlenDows:913644] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f994dedd6e7]
[GlenDows:913644] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5584f7112daf]
[GlenDows:913644] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f994d58bd90]
[GlenDows:913644] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f994d58be40]
[GlenDows:913644] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5584f7112ea5]
[GlenDows:913644] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 06 05:33 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000098 s
             total time spent:                                  0.000127 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000036 s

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
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00718 sec)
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
             time for numeric factorization:                    0.000011 s
             total time spent:                                  0.000019 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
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
[Passed] (0.00965 sec)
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000005 s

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
             total time spent:                                  0.000004 s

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
             time for numeric solve:                            0.000004 s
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
             time for numeric solve:                            0.000003 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.476866e-13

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
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.499559e-13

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
[Passed] (0.0214 sec)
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
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.0045 sec)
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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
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
[Passed] (0.00439 sec)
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
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.472785e-12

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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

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
             total time spent:                                  0.000033 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.325497e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000042 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.192702e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.504779e-12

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
             total time spent:                                  0.000004 s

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
             total time spent:                                  0.000004 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.064071e-12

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
             total time spent:                                  0.000006 s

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
[Passed] (0.0206 sec)

Total Time: 0.068 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 06 05:33 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (4.91e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.99e-05 sec)
[GlenDows:913658] *** Process received signal ***
[GlenDows:913658] Signal: Floating point exception (8)
[GlenDows:913658] Signal code: Invalid floating point operation (7)
[GlenDows:913658] Failing at address: 0x7f46fdeb0c48
[GlenDows:913658] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4702f7a520]
[GlenDows:913658] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f46fdeb0c48]
[GlenDows:913658] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f46fde3088a]
[GlenDows:913658] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f46fded0e53]
[GlenDows:913658] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f46fdbc8ab3]
[GlenDows:913658] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f46fdc85c15]
[GlenDows:913658] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f46fe094303]
[GlenDows:913658] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f46fe09d879]
[GlenDows:913658] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f46fe03e628]
[GlenDows:913658] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f46fe041c14]
[GlenDows:913658] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7f46fe041e99]
[GlenDows:913658] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4701433cf3]
[GlenDows:913658] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4702f1c64f]
[GlenDows:913658] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f4702f2b895]
[GlenDows:913658] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f470c6dfd82]
[GlenDows:913658] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f470c6e0255]
[GlenDows:913658] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5637825a459b]
[GlenDows:913658] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f47038aaceb]
[GlenDows:913658] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f47038b0c63]
[GlenDows:913658] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f47038b2b03]
[GlenDows:913658] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f47038b36e7]
[GlenDows:913658] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x56378259434f]
[GlenDows:913658] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4702f61d90]
[GlenDows:913658] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4702f61e40]
[GlenDows:913658] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x563782594445]
[GlenDows:913658] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 06 05:33 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

[GlenDows:913665] *** Process received signal ***
[GlenDows:913665] Signal: Floating point exception (8)
[GlenDows:913665] Signal code: Invalid floating point operation (7)
[GlenDows:913665] Failing at address: 0x7fdbb92dfc48
[GlenDows:913665] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdbbe3a9520]
[GlenDows:913665] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fdbb92dfc48]
[GlenDows:913665] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdbb925f88a]
[GlenDows:913665] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdbb92ffe53]
[GlenDows:913665] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdbb8ff7ab3]
[GlenDows:913665] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdbb90b4c15]
[GlenDows:913665] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdbb94c3303]
[GlenDows:913665] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdbb94cc879]
[GlenDows:913665] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdbb946d628]
[GlenDows:913665] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fdbb9470c14]
[GlenDows:913665] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdbb9470e99]
[GlenDows:913665] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdbbc862cf3]
[GlenDows:913665] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdbbe34b64f]
[GlenDows:913665] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fdbbe35a895]
[GlenDows:913665] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fdbc7b0ed82]
[GlenDows:913665] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdbc7b0f255]
[GlenDows:913665] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5642b9b1bca8]
[GlenDows:913665] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdbbecd9ceb]
[GlenDows:913665] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdbbecdfc63]
[GlenDows:913665] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fdbbece1b03]
[GlenDows:913665] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdbbece26e7]
[GlenDows:913665] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5642b9afec4f]
[GlenDows:913665] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdbbe390d90]
[GlenDows:913665] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdbbe390e40]
[GlenDows:913665] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5642b9afed45]
[GlenDows:913665] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 06 05:33 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/HelmholtzFilterUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[GlenDows:913672] *** Process received signal ***
[GlenDows:913672] Signal: Floating point exception (8)
[GlenDows:913672] Signal code: Invalid floating point operation (7)
[GlenDows:913672] Failing at address: 0x7fc26ee20c48
[GlenDows:913672] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc27509e520]
[GlenDows:913672] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fc26ee20c48]
[GlenDows:913672] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc26eda088a]
[GlenDows:913672] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc26ee40e53]
[GlenDows:913672] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc26eb38ab3]
[GlenDows:913672] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-7zfx6lvhbdqjn56et3mptjxanc52o3uh/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc26ebf5c15]
[GlenDows:913672] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc26f004303]
[GlenDows:913672] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc26f00d879]
[GlenDows:913672] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc26efae628]
[GlenDows:913672] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fc26efb1c14]
[GlenDows:913672] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-l64gnsb24ci3rtsx5b6uah5ghqzlkony/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc26efb1e99]
[GlenDows:913672] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc273557cf3]
[GlenDows:913672] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc27504064f]
[GlenDows:913672] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fc27504f895]
[GlenDows:913672] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fc27edffd82]
[GlenDows:913672] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc27ee00255]
[GlenDows:913672] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55679109d5c3]
[GlenDows:913672] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc2759ceceb]
[GlenDows:913672] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc2759d4c63]
[GlenDows:913672] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fc2759d6b03]
[GlenDows:913672] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aiunwdrs4kvbdnp27flndpeckvgfls65/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc2759d76e7]
[GlenDows:913672] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x556791094bef]
[GlenDows:913672] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc275085d90]
[GlenDows:913672] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc275085e40]
[GlenDows:913672] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x556791094ce5]
[GlenDows:913672] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 06 05:33 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/TachoSolverUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runTachoSolverUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.98e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.6e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000204 s
             total time spent:                                  0.000223 s

ExternalInterface:: factorize time 0.0003709
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000041 s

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

tacho:: solve time (10) = 0.0006922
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.000645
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

ExternalInterface:: analyze time 2.72e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000136 s
             total time spent:                                  0.000138 s

ExternalInterface:: factorize time 0.0002018
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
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

tacho:: solve time (10) = 0.0003671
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
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.0004034
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.0033 sec)

Total Time: 0.00351 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 06 05:33 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-aescnokywtkb75gdxcdopew5pe2zf27d/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/MeshMapUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests
"runMeshMapUnitTests" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0111 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00857 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00352 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00171 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00618 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.6e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (6.95e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00423 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00453 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00392 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00132 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00472 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00459 sec)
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
        = rel_err(1, 0) = 1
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
 [FAILED]  (0.00179 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00436 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.232 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.82 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 9.11 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[24272,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  11.28 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 06 05:33 MST
"runMeshMapUnitTests" time elapsed: 00:00:11
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-aawpswj/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 06 05:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (6e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (2e-05 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (7e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (5e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (2e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (3.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (8.1e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (1.5e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (1.3e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (3e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (1.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (2.2e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1e-05 sec)

Total Time: 0.000475 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 06 05:33 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 06 05:33 MST
