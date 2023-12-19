Start testing: Dec 19 04:33 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoMathHelpersUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 19 04:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.8e-06)

Running unit tests ...

[GlenDows:685091] *** Process received signal ***
[GlenDows:685091] Signal: Floating point exception (8)
[GlenDows:685091] Signal code: Invalid floating point operation (7)
[GlenDows:685091] Failing at address: 0x7efdcefc2c48
[GlenDows:685091] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efdd408e520]
[GlenDows:685091] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7efdcefc2c48]
[GlenDows:685091] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efdcef4288a]
[GlenDows:685091] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efdcefe2e53]
[GlenDows:685091] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efdcecdaab3]
[GlenDows:685091] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efdced97c15]
[GlenDows:685091] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efdcf1a6303]
[GlenDows:685091] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efdcf1af879]
[GlenDows:685091] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efdcf150628]
[GlenDows:685091] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7efdcf153c14]
[GlenDows:685091] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7efdcf153e99]
[GlenDows:685091] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7efdd2547cf3]
[GlenDows:685091] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efdd403064f]
[GlenDows:685091] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7efdd403f895]
[GlenDows:685091] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7efddd7f3d82]
[GlenDows:685091] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efddd7f4255]
[GlenDows:685091] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoMathHelpersUnitTests(+0x68f6f)[0x5622413b0f6f]
[GlenDows:685091] [17] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5622413b278d]
[GlenDows:685091] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efdd49beceb]
[GlenDows:685091] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efdd49c4c63]
[GlenDows:685091] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7efdd49c6b03]
[GlenDows:685091] [21] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efdd49c76e7]
[GlenDows:685091] [22] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x562241388b8f]
[GlenDows:685091] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efdd4075d90]
[GlenDows:685091] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efdd4075e40]
[GlenDows:685091] [25] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x562241388c85]
[GlenDows:685091] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 19 04:33 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BLASUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runBLASUnitTests" start time: Dec 19 04:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (8.3e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (0.000911 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000107 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.6e-06 sec)
[GlenDows:685098] *** Process received signal ***
[GlenDows:685098] Signal: Floating point exception (8)
[GlenDows:685098] Signal code: Invalid floating point operation (7)
[GlenDows:685098] Failing at address: 0x7f10b16ccc48
[GlenDows:685098] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f10c0b71520]
[GlenDows:685098] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f10b16ccc48]
[GlenDows:685098] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f10b164c88a]
[GlenDows:685098] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f10b16ece53]
[GlenDows:685098] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f10b13e4ab3]
[GlenDows:685098] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f10b14a1c15]
[GlenDows:685098] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f10b18b0303]
[GlenDows:685098] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f10b18b9879]
[GlenDows:685098] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f10b185a628]
[GlenDows:685098] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f10b185dc14]
[GlenDows:685098] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f10b185de99]
[GlenDows:685098] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f10b4dfbcf3]
[GlenDows:685098] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f10b832a64f]
[GlenDows:685098] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f10b8339895]
[GlenDows:685098] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f10c1acfd82]
[GlenDows:685098] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f10c1ad0255]
[GlenDows:685098] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x559eebe8bc98]
[GlenDows:685098] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f10c14a1ceb]
[GlenDows:685098] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f10c14a7c63]
[GlenDows:685098] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f10c14a9b03]
[GlenDows:685098] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f10c14aa6e7]
[GlenDows:685098] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BLASUnitTests(main+0x4f)[0x559eebe899af]
[GlenDows:685098] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f10c0b58d90]
[GlenDows:685098] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f10c0b58e40]
[GlenDows:685098] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BLASUnitTests(_start+0x25)[0x559eebe89aa5]
[GlenDows:685098] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 19 04:33 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroThermalUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runElectroThermalUnitTests" start time: Dec 19 04:33 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

[GlenDows:685105] *** Process received signal ***
[GlenDows:685105] Signal: Floating point exception (8)
[GlenDows:685105] Signal code: Invalid floating point operation (7)
[GlenDows:685105] Failing at address: 0x7f963c665c48
[GlenDows:685105] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9641731520]
[GlenDows:685105] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f963c665c48]
[GlenDows:685105] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f963c5e588a]
[GlenDows:685105] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f963c685e53]
[GlenDows:685105] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f963c37dab3]
[GlenDows:685105] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f963c43ac15]
[GlenDows:685105] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f963c849303]
[GlenDows:685105] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f963c852879]
[GlenDows:685105] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f963c7f3628]
[GlenDows:685105] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f963c7f6c14]
[GlenDows:685105] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f963c7f6e99]
[GlenDows:685105] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f963fbeacf3]
[GlenDows:685105] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f96416d364f]
[GlenDows:685105] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f96416e2895]
[GlenDows:685105] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f964ae96d82]
[GlenDows:685105] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f964ae97255]
[GlenDows:685105] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5632d50096f2]
[GlenDows:685105] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9642061ceb]
[GlenDows:685105] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9642067c63]
[GlenDows:685105] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f9642069b03]
[GlenDows:685105] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f964206a6e7]
[GlenDows:685105] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5632d500743f]
[GlenDows:685105] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9641718d90]
[GlenDows:685105] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9641718e40]
[GlenDows:685105] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5632d5007535]
[GlenDows:685105] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 19 04:34 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/EllipticNitscheUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.7e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000269 sec)
[GlenDows:685112] *** Process received signal ***
[GlenDows:685112] Signal: Floating point exception (8)
[GlenDows:685112] Signal code: Invalid floating point operation (7)
[GlenDows:685112] Failing at address: 0x7f4b63d9dc48
[GlenDows:685112] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4b68e69520]
[GlenDows:685112] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f4b63d9dc48]
[GlenDows:685112] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4b63d1d88a]
[GlenDows:685112] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4b63dbde53]
[GlenDows:685112] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4b63ab5ab3]
[GlenDows:685112] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4b63b72c15]
[GlenDows:685112] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4b63f81303]
[GlenDows:685112] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4b63f8a879]
[GlenDows:685112] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4b63f2b628]
[GlenDows:685112] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f4b63f2ec14]
[GlenDows:685112] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4b63f2ee99]
[GlenDows:685112] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4b67322cf3]
[GlenDows:685112] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4b68e0b64f]
[GlenDows:685112] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f4b68e1a895]
[GlenDows:685112] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f4b725ced82]
[GlenDows:685112] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4b725cf255]
[GlenDows:685112] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5561ccbc3d2e]
[GlenDows:685112] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4b69799ceb]
[GlenDows:685112] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4b6979fc63]
[GlenDows:685112] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f4b697a1b03]
[GlenDows:685112] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4b697a26e7]
[GlenDows:685112] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5561ccbbf96f]
[GlenDows:685112] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4b68e50d90]
[GlenDows:685112] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4b68e50e40]
[GlenDows:685112] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5561ccbbfa65]
[GlenDows:685112] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node GlenDows exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.23 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Dec 19 04:34 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/LinearMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.8e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000145 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000114 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (4.5e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (8.01e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (5.05e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.19e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.61e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.38e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.4e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.23e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (7.73e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000166 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.13e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.8e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.79e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.94e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.79e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (7.69e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (4.95e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.52e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (7.6e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.51e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.46e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.45e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.18e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.49e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.93e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (6.22e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.27e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (8.64e-05 sec)

Total Time: 0.00309 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.21 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 19 04:34 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoMaterialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000321 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.43e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.00026 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00111 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000102 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00105 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (9.28e-05 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000322 sec)

Total Time: 0.00374 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 19 04:34 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/MaterialBasisUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runMaterialBasisUnitTests" start time: Dec 19 04:34 MST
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

[Passed] (0.000273 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000157 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (8.26e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (9.05e-05 sec)

Total Time: 0.000765 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.11 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 19 04:34 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ReadDataUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runReadDataUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (4.5e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.3e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.22e-05 sec)
[GlenDows:685140] *** Process received signal ***
[GlenDows:685140] Signal: Floating point exception (8)
[GlenDows:685140] Signal code: Invalid floating point operation (7)
[GlenDows:685140] Failing at address: 0x7f28d1188c48
[GlenDows:685140] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f28d637a520]
[GlenDows:685140] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f28d1188c48]
[GlenDows:685140] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f28d110888a]
[GlenDows:685140] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f28d11a8e53]
[GlenDows:685140] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f28d0ea0ab3]
[GlenDows:685140] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f28d0f5dc15]
[GlenDows:685140] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f28d136c303]
[GlenDows:685140] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f28d1375879]
[GlenDows:685140] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f28d1316628]
[GlenDows:685140] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f28d1319c14]
[GlenDows:685140] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f28d1319e99]
[GlenDows:685140] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f28d4833cf3]
[GlenDows:685140] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f28d631c64f]
[GlenDows:685140] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f28d632b895]
[GlenDows:685140] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f28df9b9d82]
[GlenDows:685140] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f28df9ba255]
[GlenDows:685140] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x561734228a57]
[GlenDows:685140] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f28d6caaceb]
[GlenDows:685140] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f28d6cb0c63]
[GlenDows:685140] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f28d6cb2b03]
[GlenDows:685140] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f28d6cb36e7]
[GlenDows:685140] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ReadDataUnitTests(main+0x4f)[0x56173422457f]
[GlenDows:685140] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f28d6361d90]
[GlenDows:685140] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f28d6361e40]
[GlenDows:685140] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ReadDataUnitTests(_start+0x25)[0x561734224675]
[GlenDows:685140] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 19 04:34 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoSpatialModelUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

[GlenDows:685147] *** Process received signal ***
[GlenDows:685147] Signal: Floating point exception (8)
[GlenDows:685147] Signal code: Invalid floating point operation (7)
[GlenDows:685147] Failing at address: 0x7f505ef34c48
[GlenDows:685147] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5064000520]
[GlenDows:685147] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f505ef34c48]
[GlenDows:685147] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f505eeb488a]
[GlenDows:685147] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f505ef54e53]
[GlenDows:685147] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f505ec4cab3]
[GlenDows:685147] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f505ed09c15]
[GlenDows:685147] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f505f118303]
[GlenDows:685147] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f505f121879]
[GlenDows:685147] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f505f0c2628]
[GlenDows:685147] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f505f0c5c14]
[GlenDows:685147] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f505f0c5e99]
[GlenDows:685147] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f50624b9cf3]
[GlenDows:685147] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5063fa264f]
[GlenDows:685147] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f5063fb1895]
[GlenDows:685147] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f506d765d82]
[GlenDows:685147] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f506d766255]
[GlenDows:685147] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x558f27826b22]
[GlenDows:685147] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5064930ceb]
[GlenDows:685147] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5064936c63]
[GlenDows:685147] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f5064938b03]
[GlenDows:685147] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f50649396e7]
[GlenDows:685147] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x558f278243bf]
[GlenDows:685147] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5063fe7d90]
[GlenDows:685147] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5063fe7e40]
[GlenDows:685147] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x558f278244b5]
[GlenDows:685147] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 19 04:34 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElementUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runElementUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.18e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.5e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.4e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.39e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (9e-06 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (1.9e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.7e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.21e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.2e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.2e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.2e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.18e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.9e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.00015 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000158 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.6e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.1e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.86e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.5e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.5e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000117 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.09e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.34e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.9e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.2e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (7.2e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.5e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (1.82e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.2e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (9.5e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.2e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.1e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.75e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (3.82e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.5e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.18e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.6e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.1e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.6e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.34e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (5.98e-05 sec)
[GlenDows:685154] *** Process received signal ***
[GlenDows:685154] Signal: Floating point exception (8)
[GlenDows:685154] Signal code: Invalid floating point operation (7)
[GlenDows:685154] Failing at address: 0x7fbe0c660c48
[GlenDows:685154] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbe1a82f520]
[GlenDows:685154] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fbe0c660c48]
[GlenDows:685154] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbe0c5e088a]
[GlenDows:685154] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbe0c680e53]
[GlenDows:685154] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbe0c378ab3]
[GlenDows:685154] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbe0c435c15]
[GlenDows:685154] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbe0c844303]
[GlenDows:685154] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbe0c84d879]
[GlenDows:685154] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbe0c7ee628]
[GlenDows:685154] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fbe0c7f1c14]
[GlenDows:685154] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbe0c7f1e99]
[GlenDows:685154] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbe0fd7ccf3]
[GlenDows:685154] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbe11fe864f]
[GlenDows:685154] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fbe11ff7895]
[GlenDows:685154] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fbe1b2b7d82]
[GlenDows:685154] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbe1b2b8255]
[GlenDows:685154] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56492875e348]
[GlenDows:685154] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbe1b15fceb]
[GlenDows:685154] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbe1b165c63]
[GlenDows:685154] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fbe1b167b03]
[GlenDows:685154] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbe1b1686e7]
[GlenDows:685154] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElementUnitTests(main+0x4f)[0x564928733e6f]
[GlenDows:685154] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbe1a816d90]
[GlenDows:685154] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbe1a816e40]
[GlenDows:685154] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElementUnitTests(_start+0x25)[0x564928733f65]
[GlenDows:685154] *** End of error message ***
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
"runElementUnitTests" end time: Dec 19 04:34 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/PlatoMathTypesUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.7e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000267 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.29e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.28e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (7.2e-06 sec)

Total Time: 0.000537 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.10 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 19 04:34 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/TensorNormUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runTensorNormUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.9e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000199 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (6.07e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (7.18e-05 sec)

Total Time: 0.000517 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.12 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 19 04:34 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.4e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.3e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.1e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.3e-06 sec)

Total Time: 0.000172 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 19 04:34 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runThermostaticUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000179 sec)
[GlenDows:685182] *** Process received signal ***
[GlenDows:685182] Signal: Floating point exception (8)
[GlenDows:685182] Signal code: Invalid floating point operation (7)
[GlenDows:685182] Failing at address: 0x7ff303655c48
[GlenDows:685182] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff308721520]
[GlenDows:685182] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff303655c48]
[GlenDows:685182] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff3035d588a]
[GlenDows:685182] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff303675e53]
[GlenDows:685182] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff30336dab3]
[GlenDows:685182] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff30342ac15]
[GlenDows:685182] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff303839303]
[GlenDows:685182] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff303842879]
[GlenDows:685182] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff3037e3628]
[GlenDows:685182] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff3037e6c14]
[GlenDows:685182] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff3037e6e99]
[GlenDows:685182] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff306bdacf3]
[GlenDows:685182] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff3086c364f]
[GlenDows:685182] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff3086d2895]
[GlenDows:685182] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7ff311e86d82]
[GlenDows:685182] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff311e87255]
[GlenDows:685182] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5557b920a8e8]
[GlenDows:685182] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff309051ceb]
[GlenDows:685182] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff309057c63]
[GlenDows:685182] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff309059b03]
[GlenDows:685182] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff30905a6e7]
[GlenDows:685182] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5557b91fa2af]
[GlenDows:685182] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff308708d90]
[GlenDows:685182] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff308708e40]
[GlenDows:685182] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5557b91fa3a5]
[GlenDows:685182] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 19 04:34 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runElastostaticUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

[GlenDows:685189] *** Process received signal ***
[GlenDows:685189] Signal: Floating point exception (8)
[GlenDows:685189] Signal code: Invalid floating point operation (7)
[GlenDows:685189] Failing at address: 0x7faa7c781c48
[GlenDows:685189] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7faa8184d520]
[GlenDows:685189] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7faa7c781c48]
[GlenDows:685189] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7faa7c70188a]
[GlenDows:685189] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7faa7c7a1e53]
[GlenDows:685189] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7faa7c499ab3]
[GlenDows:685189] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7faa7c556c15]
[GlenDows:685189] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7faa7c965303]
[GlenDows:685189] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7faa7c96e879]
[GlenDows:685189] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7faa7c90f628]
[GlenDows:685189] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7faa7c912c14]
[GlenDows:685189] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7faa7c912e99]
[GlenDows:685189] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7faa7fd06cf3]
[GlenDows:685189] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7faa817ef64f]
[GlenDows:685189] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7faa817fe895]
[GlenDows:685189] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7faa8afb2d82]
[GlenDows:685189] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faa8afb3255]
[GlenDows:685189] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f76a67c483]
[GlenDows:685189] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7faa8217dceb]
[GlenDows:685189] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7faa82183c63]
[GlenDows:685189] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7faa82185b03]
[GlenDows:685189] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7faa821866e7]
[GlenDows:685189] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55f76a66c30f]
[GlenDows:685189] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7faa81834d90]
[GlenDows:685189] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7faa81834e40]
[GlenDows:685189] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55f76a66c405]
[GlenDows:685189] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 19 04:34 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/Elastic_Tet10UnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.5e-06)

Running unit tests ...

[GlenDows:685196] *** Process received signal ***
[GlenDows:685196] Signal: Floating point exception (8)
[GlenDows:685196] Signal code: Invalid floating point operation (7)
[GlenDows:685196] Failing at address: 0x7f20b01d6c48
[GlenDows:685196] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f20b52a2520]
[GlenDows:685196] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f20b01d6c48]
[GlenDows:685196] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f20b015688a]
[GlenDows:685196] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f20b01f6e53]
[GlenDows:685196] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f20afeeeab3]
[GlenDows:685196] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f20affabc15]
[GlenDows:685196] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f20b03ba303]
[GlenDows:685196] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f20b03c3879]
[GlenDows:685196] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f20b0364628]
[GlenDows:685196] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f20b0367c14]
[GlenDows:685196] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f20b0367e99]
[GlenDows:685196] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f20b375bcf3]
[GlenDows:685196] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f20b524464f]
[GlenDows:685196] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f20b5253895]
[GlenDows:685196] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f20bea07d82]
[GlenDows:685196] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f20bea08255]
[GlenDows:685196] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55b08ce70973]
[GlenDows:685196] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f20b5bd2ceb]
[GlenDows:685196] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f20b5bd8c63]
[GlenDows:685196] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f20b5bdab03]
[GlenDows:685196] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f20b5bdb6e7]
[GlenDows:685196] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55b08ce5bbcf]
[GlenDows:685196] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f20b5289d90]
[GlenDows:685196] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f20b5289e40]
[GlenDows:685196] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55b08ce5bcc5]
[GlenDows:685196] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 19 04:34 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runThermoelasticUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[GlenDows:685203] *** Process received signal ***
[GlenDows:685203] Signal: Floating point exception (8)
[GlenDows:685203] Signal code: Invalid floating point operation (7)
[GlenDows:685203] Failing at address: 0x7ff2f48a0c48
[GlenDows:685203] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff2f996c520]
[GlenDows:685203] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7ff2f48a0c48]
[GlenDows:685203] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff2f482088a]
[GlenDows:685203] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff2f48c0e53]
[GlenDows:685203] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff2f45b8ab3]
[GlenDows:685203] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff2f4675c15]
[GlenDows:685203] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff2f4a84303]
[GlenDows:685203] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff2f4a8d879]
[GlenDows:685203] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff2f4a2e628]
[GlenDows:685203] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7ff2f4a31c14]
[GlenDows:685203] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff2f4a31e99]
[GlenDows:685203] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff2f7e25cf3]
[GlenDows:685203] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff2f990e64f]
[GlenDows:685203] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7ff2f991d895]
[GlenDows:685203] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7ff3030cf53d]
[GlenDows:685203] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x7a)[0x564fbb3c9c2a]
[GlenDows:685203] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff2fa29cceb]
[GlenDows:685203] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff2fa2a2c63]
[GlenDows:685203] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7ff2fa2a4b03]
[GlenDows:685203] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff2fa2a56e7]
[GlenDows:685203] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x564fbb3c695f]
[GlenDows:685203] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff2f9953d90]
[GlenDows:685203] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff2f9953e40]
[GlenDows:685203] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x564fbb3c6a55]
[GlenDows:685203] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 19 04:34 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runAugLagStressUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.7e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (5.33e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.89e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.1e-05 sec)
[GlenDows:685210] *** Process received signal ***
[GlenDows:685210] Signal: Floating point exception (8)
[GlenDows:685210] Signal code: Invalid floating point operation (7)
[GlenDows:685210] Failing at address: 0x7f6abc1a4c48
[GlenDows:685210] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6ac2424520]
[GlenDows:685210] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f6abc1a4c48]
[GlenDows:685210] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6abc12488a]
[GlenDows:685210] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6abc1c4e53]
[GlenDows:685210] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6abbebcab3]
[GlenDows:685210] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6abbf79c15]
[GlenDows:685210] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6abc388303]
[GlenDows:685210] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6abc391879]
[GlenDows:685210] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6abc332628]
[GlenDows:685210] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f6abc335c14]
[GlenDows:685210] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6abc335e99]
[GlenDows:685210] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6ac08ddcf3]
[GlenDows:685210] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6ac23c664f]
[GlenDows:685210] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f6ac23d5895]
[GlenDows:685210] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f6acc185d82]
[GlenDows:685210] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6acc186255]
[GlenDows:685210] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x560d37008f88]
[GlenDows:685210] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6ac2d54ceb]
[GlenDows:685210] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6ac2d5ac63]
[GlenDows:685210] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f6ac2d5cb03]
[GlenDows:685210] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6ac2d5d6e7]
[GlenDows:685210] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressUnitTests(main+0x4f)[0x560d36fff74f]
[GlenDows:685210] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6ac240bd90]
[GlenDows:685210] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6ac240be40]
[GlenDows:685210] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressUnitTests(_start+0x25)[0x560d36fff845]
[GlenDows:685210] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 19 04:34 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectrostaticsUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runElectrostaticsUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

[GlenDows:685217] *** Process received signal ***
[GlenDows:685217] Signal: Floating point exception (8)
[GlenDows:685217] Signal code: Invalid floating point operation (7)
[GlenDows:685217] Failing at address: 0x7f850bc20c48
[GlenDows:685217] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8510cec520]
[GlenDows:685217] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f850bc20c48]
[GlenDows:685217] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f850bba088a]
[GlenDows:685217] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f850bc40e53]
[GlenDows:685217] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f850b938ab3]
[GlenDows:685217] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f850b9f5c15]
[GlenDows:685217] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f850be04303]
[GlenDows:685217] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f850be0d879]
[GlenDows:685217] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f850bdae628]
[GlenDows:685217] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f850bdb1c14]
[GlenDows:685217] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f850bdb1e99]
[GlenDows:685217] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f850f1a5cf3]
[GlenDows:685217] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8510c8e64f]
[GlenDows:685217] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f8510c9d895]
[GlenDows:685217] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f851a451d82]
[GlenDows:685217] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f851a452255]
[GlenDows:685217] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fb18425798]
[GlenDows:685217] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f851161cceb]
[GlenDows:685217] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8511622c63]
[GlenDows:685217] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f8511624b03]
[GlenDows:685217] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f85116256e7]
[GlenDows:685217] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55fb18420a6f]
[GlenDows:685217] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8510cd3d90]
[GlenDows:685217] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8510cd3e40]
[GlenDows:685217] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55fb18420b65]
[GlenDows:685217] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 19 04:34 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroelasticUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runElectroelasticUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9e-07)

Running unit tests ...

[GlenDows:685224] *** Process received signal ***
[GlenDows:685224] Signal: Floating point exception (8)
[GlenDows:685224] Signal code: Invalid floating point operation (7)
[GlenDows:685224] Failing at address: 0x7fd29984dc48
[GlenDows:685224] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd29e919520]
[GlenDows:685224] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7fd29984dc48]
[GlenDows:685224] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd2997cd88a]
[GlenDows:685224] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd29986de53]
[GlenDows:685224] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd299565ab3]
[GlenDows:685224] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd299622c15]
[GlenDows:685224] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd299a31303]
[GlenDows:685224] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd299a3a879]
[GlenDows:685224] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd2999db628]
[GlenDows:685224] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7fd2999dec14]
[GlenDows:685224] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd2999dee99]
[GlenDows:685224] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd29cdd2cf3]
[GlenDows:685224] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd29e8bb64f]
[GlenDows:685224] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7fd29e8ca895]
[GlenDows:685224] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7fd2a807ed82]
[GlenDows:685224] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd2a807f255]
[GlenDows:685224] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x5580a8eb5ea3]
[GlenDows:685224] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd29f249ceb]
[GlenDows:685224] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd29f24fc63]
[GlenDows:685224] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7fd29f251b03]
[GlenDows:685224] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd29f2526e7]
[GlenDows:685224] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x5580a8eb3f2f]
[GlenDows:685224] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd29e900d90]
[GlenDows:685224] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd29e900e40]
[GlenDows:685224] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x5580a8eb4025]
[GlenDows:685224] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 19 04:34 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolutionFunctionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

[GlenDows:685231] *** Process received signal ***
[GlenDows:685231] Signal: Floating point exception (8)
[GlenDows:685231] Signal code: Invalid floating point operation (7)
[GlenDows:685231] Failing at address: 0x7f0fc8a0ec48
[GlenDows:685231] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0fcdada520]
[GlenDows:685231] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f0fc8a0ec48]
[GlenDows:685231] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0fc898e88a]
[GlenDows:685231] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0fc8a2ee53]
[GlenDows:685231] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0fc8726ab3]
[GlenDows:685231] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0fc87e3c15]
[GlenDows:685231] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0fc8bf2303]
[GlenDows:685231] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0fc8bfb879]
[GlenDows:685231] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0fc8b9c628]
[GlenDows:685231] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f0fc8b9fc14]
[GlenDows:685231] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0fc8b9fe99]
[GlenDows:685231] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0fcbf93cf3]
[GlenDows:685231] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0fcda7c64f]
[GlenDows:685231] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f0fcda8b895]
[GlenDows:685231] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x15d)[0x7f0fd723d53d]
[GlenDows:685231] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55ac45164562]
[GlenDows:685231] [16] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0fce40aceb]
[GlenDows:685231] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0fce410c63]
[GlenDows:685231] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f0fce412b03]
[GlenDows:685231] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0fce4136e7]
[GlenDows:685231] [20] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55ac4516284f]
[GlenDows:685231] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0fcdac1d90]
[GlenDows:685231] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0fcdac1e40]
[GlenDows:685231] [23] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55ac45162945]
[GlenDows:685231] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 19 04:34 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolverInterfaceUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.7e-06)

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
             time for copying A into supernodes:                0.001574 s
             time for numeric factorization:                    0.000158 s
             total time spent:                                  0.001732 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000037 s

TachoSolver: Release
====================
[Passed] (0.00238 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000179 sec)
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
             total time spent:                                  0.000008 s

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
[Passed] (0.000165 sec)
[GlenDows:685238] *** Process received signal ***
[GlenDows:685238] Signal: Floating point exception (8)
[GlenDows:685238] Signal code: Invalid floating point operation (7)
[GlenDows:685238] Failing at address: 0x7f439f984c48
[GlenDows:685238] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f43a55c8520]
[GlenDows:685238] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f439f984c48]
[GlenDows:685238] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f439f90488a]
[GlenDows:685238] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f439f9a4e53]
[GlenDows:685238] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f439f69cab3]
[GlenDows:685238] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f439f759c15]
[GlenDows:685238] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f439fb68303]
[GlenDows:685238] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f439fb71879]
[GlenDows:685238] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f439fb12628]
[GlenDows:685238] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f439fb15c14]
[GlenDows:685238] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f439fb15e99]
[GlenDows:685238] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f43a3a81cf3]
[GlenDows:685238] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f43a556a64f]
[GlenDows:685238] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f43a5579895]
[GlenDows:685238] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f43af972d82]
[GlenDows:685238] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f43af973255]
[GlenDows:685238] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55982784ba56]
[GlenDows:685238] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f43a5ef8ceb]
[GlenDows:685238] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f43a5efec63]
[GlenDows:685238] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f43a5f00b03]
[GlenDows:685238] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f43a5f016e7]
[GlenDows:685238] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55982783dfef]
[GlenDows:685238] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f43a55afd90]
[GlenDows:685238] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f43a55afe40]
[GlenDows:685238] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55982783e0e5]
[GlenDows:685238] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 19 04:34 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000245 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.36e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000182 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (3.75e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.68e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.44e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.38e-05 sec)
[GlenDows:685245] *** Process received signal ***
[GlenDows:685245] Signal: Floating point exception (8)
[GlenDows:685245] Signal code: Invalid floating point operation (7)
[GlenDows:685245] Failing at address: 0x7f5f9512ec48
[GlenDows:685245] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5f9b3ae520]
[GlenDows:685245] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f5f9512ec48]
[GlenDows:685245] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5f950ae88a]
[GlenDows:685245] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5f9514ee53]
[GlenDows:685245] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5f94e46ab3]
[GlenDows:685245] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5f94f03c15]
[GlenDows:685245] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5f95312303]
[GlenDows:685245] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5f9531b879]
[GlenDows:685245] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5f952bc628]
[GlenDows:685245] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f5f952bfc14]
[GlenDows:685245] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5f952bfe99]
[GlenDows:685245] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5f99867cf3]
[GlenDows:685245] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5f9b35064f]
[GlenDows:685245] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f5f9b35f895]
[GlenDows:685245] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f5fa510fd82]
[GlenDows:685245] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5fa5110255]
[GlenDows:685245] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b09c79baf8]
[GlenDows:685245] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5f9bcdeceb]
[GlenDows:685245] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5f9bce4c63]
[GlenDows:685245] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f5f9bce6b03]
[GlenDows:685245] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5f9bce76e7]
[GlenDows:685245] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55b09c792e0f]
[GlenDows:685245] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5f9b395d90]
[GlenDows:685245] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5f9b395e40]
[GlenDows:685245] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55b09c792f05]
[GlenDows:685245] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 19 04:34 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/MultipointConstraintUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.2e-06)

Running unit tests ...

[GlenDows:685252] *** Process received signal ***
[GlenDows:685252] Signal: Floating point exception (8)
[GlenDows:685252] Signal code: Invalid floating point operation (7)
[GlenDows:685252] Failing at address: 0x7f15af869c48
[GlenDows:685252] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f15b5a5a520]
[GlenDows:685252] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f15af869c48]
[GlenDows:685252] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f15af7e988a]
[GlenDows:685252] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f15af889e53]
[GlenDows:685252] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f15af581ab3]
[GlenDows:685252] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f15af63ec15]
[GlenDows:685252] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f15afa4d303]
[GlenDows:685252] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f15afa56879]
[GlenDows:685252] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f15af9f7628]
[GlenDows:685252] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f15af9fac14]
[GlenDows:685252] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f15af9fae99]
[GlenDows:685252] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f15b3f13cf3]
[GlenDows:685252] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f15b59fc64f]
[GlenDows:685252] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f15b5a0b895]
[GlenDows:685252] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f15bf84ad82]
[GlenDows:685252] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f15bf84b255]
[GlenDows:685252] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x561cf58438d5]
[GlenDows:685252] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f15b638aceb]
[GlenDows:685252] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f15b6390c63]
[GlenDows:685252] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f15b6392b03]
[GlenDows:685252] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f15b63936e7]
[GlenDows:685252] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x561cf583fdaf]
[GlenDows:685252] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f15b5a41d90]
[GlenDows:685252] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f15b5a41e40]
[GlenDows:685252] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x561cf583fea5]
[GlenDows:685252] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 19 04:34 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.3e-06)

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
             time for copying A into supernodes:                0.009269 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.009331 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000039 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.0164 sec)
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
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000027 s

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00469 sec)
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
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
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
             time for extra work e.g.,copy rhs:                 0.000002 s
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
             total time spent:                                  0.000004 s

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
             time for numeric solve:                            0.000003 s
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
             total time spent:                                  0.000005 s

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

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
             total time spent:                                  0.000032 s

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
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000031 s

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
             time for numeric solve:                            0.000005 s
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
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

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
             total time spent:                                  0.000031 s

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
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000031 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.499559e-13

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
[Passed] (0.0231 sec)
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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.027742e-13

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
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.00477 sec)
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
[Passed] (0.00442 sec)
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
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000030 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.472785e-12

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
             time for extra work e.g.,copy rhs:                 0.000002 s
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
             total time spent:                                  0.000005 s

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
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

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
             total time spent:                                  0.000005 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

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
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.377097e-12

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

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
             time for numeric solve:                            0.000029 s
             total time spent:                                  0.000030 s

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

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
             total time spent:                                  0.000005 s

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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000006 s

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
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000048 s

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
             total time spent:                                  0.000031 s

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
[Passed] (0.0234 sec)

Total Time: 0.0771 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 19 04:34 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.25e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.07e-05 sec)
[GlenDows:685266] *** Process received signal ***
[GlenDows:685266] Signal: Floating point exception (8)
[GlenDows:685266] Signal code: Invalid floating point operation (7)
[GlenDows:685266] Failing at address: 0x7f78f4f45c48
[GlenDows:685266] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f78fa011520]
[GlenDows:685266] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f78f4f45c48]
[GlenDows:685266] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78f4ec588a]
[GlenDows:685266] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78f4f65e53]
[GlenDows:685266] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f78f4c5dab3]
[GlenDows:685266] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f78f4d1ac15]
[GlenDows:685266] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f78f5129303]
[GlenDows:685266] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f78f5132879]
[GlenDows:685266] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f78f50d3628]
[GlenDows:685266] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f78f50d6c14]
[GlenDows:685266] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f78f50d6e99]
[GlenDows:685266] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f78f84cacf3]
[GlenDows:685266] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f78f9fb364f]
[GlenDows:685266] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f78f9fc2895]
[GlenDows:685266] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f7903776d82]
[GlenDows:685266] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7903777255]
[GlenDows:685266] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55c44105259b]
[GlenDows:685266] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f78fa941ceb]
[GlenDows:685266] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f78fa947c63]
[GlenDows:685266] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f78fa949b03]
[GlenDows:685266] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f78fa94a6e7]
[GlenDows:685266] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55c44104234f]
[GlenDows:685266] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f78f9ff8d90]
[GlenDows:685266] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f78f9ff8e40]
[GlenDows:685266] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55c441042445]
[GlenDows:685266] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 19 04:34 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

[GlenDows:685273] *** Process received signal ***
[GlenDows:685273] Signal: Floating point exception (8)
[GlenDows:685273] Signal code: Invalid floating point operation (7)
[GlenDows:685273] Failing at address: 0x7f2ffb527c48
[GlenDows:685273] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f30005f3520]
[GlenDows:685273] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f2ffb527c48]
[GlenDows:685273] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2ffb4a788a]
[GlenDows:685273] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2ffb547e53]
[GlenDows:685273] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2ffb23fab3]
[GlenDows:685273] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2ffb2fcc15]
[GlenDows:685273] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2ffb70b303]
[GlenDows:685273] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2ffb714879]
[GlenDows:685273] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2ffb6b5628]
[GlenDows:685273] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f2ffb6b8c14]
[GlenDows:685273] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2ffb6b8e99]
[GlenDows:685273] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2ffeaaccf3]
[GlenDows:685273] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f300059564f]
[GlenDows:685273] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f30005a4895]
[GlenDows:685273] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f3009d58d82]
[GlenDows:685273] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3009d59255]
[GlenDows:685273] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562a91614ca8]
[GlenDows:685273] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3000f23ceb]
[GlenDows:685273] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3000f29c63]
[GlenDows:685273] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f3000f2bb03]
[GlenDows:685273] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3000f2c6e7]
[GlenDows:685273] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x562a915f7c4f]
[GlenDows:685273] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f30005dad90]
[GlenDows:685273] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f30005dae40]
[GlenDows:685273] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x562a915f7d45]
[GlenDows:685273] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 19 04:34 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/HelmholtzFilterUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[GlenDows:685280] *** Process received signal ***
[GlenDows:685280] Signal: Floating point exception (8)
[GlenDows:685280] Signal code: Invalid floating point operation (7)
[GlenDows:685280] Failing at address: 0x7f51f86d7c48
[GlenDows:685280] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f51fe957520]
[GlenDows:685280] [ 1] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T__init_native_float_types+0xbc8)[0x7f51f86d7c48]
[GlenDows:685280] [ 2] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f51f865788a]
[GlenDows:685280] [ 3] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f51f86f7e53]
[GlenDows:685280] [ 4] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f51f83efab3]
[GlenDows:685280] [ 5] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/hdf5-1.14.3-zuzztnlti5cctkgptqhuwdfkruff3vfr/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f51f84acc15]
[GlenDows:685280] [ 6] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f51f88bb303]
[GlenDows:685280] [ 7] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f51f88c4879]
[GlenDows:685280] [ 8] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f51f8865628]
[GlenDows:685280] [ 9] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(NC_create+0xc4)[0x7f51f8868c14]
[GlenDows:685280] [10] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/netcdf-c-4.9.2-lvtrjb7rbmtcqjyqd6i7izulyejjdryg/lib/libnetcdf.so.19(nc__create+0x19)[0x7f51f8868e99]
[GlenDows:685280] [11] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libexodus.so.14(ex_create_int+0x83)[0x7f51fce10cf3]
[GlenDows:685280] [12] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f51fe8f964f]
[GlenDows:685280] [13] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x465)[0x7f51fe908895]
[GlenDows:685280] [14] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x122)[0x7f52086b8d82]
[GlenDows:685280] [15] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f52086b9255]
[GlenDows:685280] [16] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x559391a165c3]
[GlenDows:685280] [17] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f51ff287ceb]
[GlenDows:685280] [18] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f51ff28dc63]
[GlenDows:685280] [19] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1813)[0x7f51ff28fb03]
[GlenDows:685280] [20] /home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/trilinos-14.0.0-aem52ff7wntdri2xmcc4kjch4ay3o665/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f51ff2906e7]
[GlenDows:685280] [21] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x559391a0dbef]
[GlenDows:685280] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f51fe93ed90]
[GlenDows:685280] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f51fe93ee40]
[GlenDows:685280] [24] /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x559391a0dce5]
[GlenDows:685280] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 19 04:34 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/TachoSolverUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runTachoSolverUnitTests" start time: Dec 19 04:34 MST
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

ExternalInterface:: analyze time 4.14e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 5.6e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000170 s
             total time spent:                                  0.000185 s

ExternalInterface:: factorize time 0.0002165
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000027 s
             total time spent:                                  0.000028 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.0005935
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
             time for numeric solve:                            0.000000 s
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

tacho:: solve time (10) = 0.0005397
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

ExternalInterface:: analyze time 6.25e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.88e-05
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000115 s
             total time spent:                                  0.000117 s

ExternalInterface:: factorize time 0.000203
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

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000032 s
             total time spent:                                  0.000033 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.0006777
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
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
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
             total time spent:                                  0.000003 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.0005024
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00338 sec)

Total Time: 0.00347 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 19 04:34 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/home/hansen/Codes/Morphorm/spack/opt/spack/linux-ubuntu22.04-skylake/gcc-11.4.0/openmpi-4.1.3-ruwcfrudjpvvafqwxvux2ejho7nykmc5/bin/mpirun" "-npernode" "1" "-n" "1" "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/MeshMapUnitTests"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests
"runMeshMapUnitTests" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.4e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0115 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0073 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.0039 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00215 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00724 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000162 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (5.02e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00503 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0054 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00555 sec)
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
 [FAILED]  (0.00184 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00576 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00482 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

FILE: /home/hansen/Codes/Morphorm/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, -5.55112e-16) = 1
          <= tol = 1e-12 : FAILED
 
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
 [FAILED]  (0.00151 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /home/hansen/Codes/Morphorm/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00446 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.24 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.72 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 9.03 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[56111,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  11.20 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 19 04:34 MST
"runMeshMapUnitTests" time elapsed: 00:00:11
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /home/hansen/Codes/Morphorm/analyze/spack-build-2e7khxe/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 19 04:34 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (8e-06 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (5e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (3e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (6e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (2e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (2e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (1e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (2e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (5e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (2e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (1e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (6e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (5.4e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (1.9e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (1.2e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (2e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (1.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (8e-06 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (2e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1e-05 sec)

Total Time: 0.000329 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.01 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 19 04:34 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 19 04:34 MST
