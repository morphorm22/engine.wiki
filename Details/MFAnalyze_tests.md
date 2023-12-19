Start testing: Dec 19 05:21 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

Running unit tests ...

[strallc:1012819] *** Process received signal ***
[strallc:1012819] Signal: Floating point exception (8)
[strallc:1012819] Signal code: Invalid floating point operation (7)
[strallc:1012819] Failing at address: 0x7fb912348120
[strallc:1012819] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb918e42520]
[strallc:1012819] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb912348120]
[strallc:1012819] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb9122c8c1a]
[strallc:1012819] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb9123683e3]
[strallc:1012819] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb912064a13]
[strallc:1012819] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb912120ce5]
[strallc:1012819] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb913ef12c3]
[strallc:1012819] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb913efa7f9]
[strallc:1012819] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb913e9b628]
[strallc:1012819] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb913e9ec2d]
[strallc:1012819] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb913e9eea9]
[strallc:1012819] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb919996d23]
[strallc:1012819] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb919f1248f]
[strallc:1012819] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb919f21d75]
[strallc:1012819] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb922a38da5]
[strallc:1012819] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb922a39285]
[strallc:1012819] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoMathHelpersUnitTests(+0x67796)[0x558e7f90d796]
[strallc:1012819] [17] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x558e7f90f1ad]
[strallc:1012819] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb922a051cb]
[strallc:1012819] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb922a0b183]
[strallc:1012819] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb922a0d093]
[strallc:1012819] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb922a0dc57]
[strallc:1012819] [22] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x558e7f8e5b7f]
[strallc:1012819] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb918e29d90]
[strallc:1012819] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb918e29e40]
[strallc:1012819] [25] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x558e7f8e5c75]
[strallc:1012819] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 19 05:21 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runBLASUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.02e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.57e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.25e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.36e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.86e-06 sec)
[strallc:1012825] *** Process received signal ***
[strallc:1012825] Signal: Floating point exception (8)
[strallc:1012825] Signal code: Invalid floating point operation (7)
[strallc:1012825] Failing at address: 0x7fae6cf48120
[strallc:1012825] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fae7c642520]
[strallc:1012825] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fae6cf48120]
[strallc:1012825] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fae6cec8c1a]
[strallc:1012825] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fae6cf683e3]
[strallc:1012825] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fae6cc64a13]
[strallc:1012825] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fae6cd20ce5]
[strallc:1012825] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fae6daf12c3]
[strallc:1012825] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fae6dafa7f9]
[strallc:1012825] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fae6da9b628]
[strallc:1012825] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fae6da9ec2d]
[strallc:1012825] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fae6da9eea9]
[strallc:1012825] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fae7cc4ed23]
[strallc:1012825] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fae7d84f48f]
[strallc:1012825] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fae7d85ed75]
[strallc:1012825] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fae7d92cda5]
[strallc:1012825] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fae7d92d285]
[strallc:1012825] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x56193a1efca8]
[strallc:1012825] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fae7d8fb1cb]
[strallc:1012825] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fae7d901183]
[strallc:1012825] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fae7d903093]
[strallc:1012825] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fae7d903c57]
[strallc:1012825] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BLASUnitTests(main+0x4f)[0x56193a1ed9af]
[strallc:1012825] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fae7c629d90]
[strallc:1012825] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fae7c629e40]
[strallc:1012825] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BLASUnitTests(_start+0x25)[0x56193a1edaa5]
[strallc:1012825] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 19 05:21 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runElectroThermalUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

[strallc:1012831] *** Process received signal ***
[strallc:1012831] Signal: Floating point exception (8)
[strallc:1012831] Signal code: Invalid floating point operation (7)
[strallc:1012831] Failing at address: 0x7f3f95948120
[strallc:1012831] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3f9c442520]
[strallc:1012831] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3f95948120]
[strallc:1012831] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3f958c8c1a]
[strallc:1012831] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3f959683e3]
[strallc:1012831] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3f95664a13]
[strallc:1012831] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3f95720ce5]
[strallc:1012831] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3f974f12c3]
[strallc:1012831] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3f974fa7f9]
[strallc:1012831] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3f9749b628]
[strallc:1012831] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3f9749ec2d]
[strallc:1012831] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3f9749eea9]
[strallc:1012831] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3f9cb8ad23]
[strallc:1012831] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3f9d50148f]
[strallc:1012831] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3f9d510d75]
[strallc:1012831] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3fa5f41da5]
[strallc:1012831] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3fa5f42285]
[strallc:1012831] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5560b9690712]
[strallc:1012831] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3fa5de71cb]
[strallc:1012831] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3fa5ded183]
[strallc:1012831] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3fa5def093]
[strallc:1012831] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3fa5defc57]
[strallc:1012831] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5560b968e44f]
[strallc:1012831] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3f9c429d90]
[strallc:1012831] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3f9c429e40]
[strallc:1012831] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5560b968e545]
[strallc:1012831] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 19 05:21 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.77e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000302 sec)
[strallc:1012837] *** Process received signal ***
[strallc:1012837] Signal: Floating point exception (8)
[strallc:1012837] Signal code: Invalid floating point operation (7)
[strallc:1012837] Failing at address: 0x7f0b85548120
[strallc:1012837] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0b8c042520]
[strallc:1012837] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0b85548120]
[strallc:1012837] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0b854c8c1a]
[strallc:1012837] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0b855683e3]
[strallc:1012837] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0b85264a13]
[strallc:1012837] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0b85320ce5]
[strallc:1012837] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0b870f12c3]
[strallc:1012837] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0b870fa7f9]
[strallc:1012837] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0b8709b628]
[strallc:1012837] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0b8709ec2d]
[strallc:1012837] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0b8709eea9]
[strallc:1012837] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0b8d120d23]
[strallc:1012837] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0b8d1a648f]
[strallc:1012837] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0b8d1b5d75]
[strallc:1012837] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0b95bdeda5]
[strallc:1012837] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0b95bdf285]
[strallc:1012837] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55aa79cc9d6e]
[strallc:1012837] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0b8d2b91cb]
[strallc:1012837] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0b8d2bf183]
[strallc:1012837] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0b8d2c1093]
[strallc:1012837] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0b8d2c1c57]
[strallc:1012837] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55aa79cc58df]
[strallc:1012837] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0b8c029d90]
[strallc:1012837] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0b8c029e40]
[strallc:1012837] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55aa79cc59d5]
[strallc:1012837] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 19 05:21 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.71e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00014 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000105 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.72e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.5e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.48e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.26e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.27e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.4e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.33e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.24e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.59e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.00016 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (6.12e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.64e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (5.38e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (5.59e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (5.66e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (5.23e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.65e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (5.22e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (5.1e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.06e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5.02e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (5e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (5.01e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (5.01e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (5e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (5.05e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (5.01e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.99e-05 sec)

Total Time: 0.00196 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 19 05:21 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.05e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000177 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.24e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000155 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00124 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000127 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00123 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000115 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000303 sec)

Total Time: 0.0035 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 19 05:21 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runMaterialBasisUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000382 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000146 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000125 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000146 sec)

Total Time: 0.000928 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 19 05:21 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runReadDataUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.06e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.16e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.45e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.07e-05 sec)
[strallc:1012861] *** Process received signal ***
[strallc:1012861] Signal: Floating point exception (8)
[strallc:1012861] Signal code: Invalid floating point operation (7)
[strallc:1012861] Failing at address: 0x7f1ceb348120
[strallc:1012861] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1cf1e42520]
[strallc:1012861] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1ceb348120]
[strallc:1012861] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1ceb2c8c1a]
[strallc:1012861] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1ceb3683e3]
[strallc:1012861] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1ceb064a13]
[strallc:1012861] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1ceb120ce5]
[strallc:1012861] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1cecef12c3]
[strallc:1012861] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1cecefa7f9]
[strallc:1012861] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1cece9b628]
[strallc:1012861] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1cece9ec2d]
[strallc:1012861] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1cece9eea9]
[strallc:1012861] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1cf2985d23]
[strallc:1012861] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1cf2f0148f]
[strallc:1012861] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1cf2f10d75]
[strallc:1012861] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1cfb8fcda5]
[strallc:1012861] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1cfb8fd285]
[strallc:1012861] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56258badf927]
[strallc:1012861] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1cfb8c91cb]
[strallc:1012861] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1cfb8cf183]
[strallc:1012861] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1cfb8d1093]
[strallc:1012861] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1cfb8d1c57]
[strallc:1012861] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ReadDataUnitTests(main+0x4f)[0x56258badb57f]
[strallc:1012861] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1cf1e29d90]
[strallc:1012861] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1cf1e29e40]
[strallc:1012861] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ReadDataUnitTests(_start+0x25)[0x56258badb675]
[strallc:1012861] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 19 05:21 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.07e-06)

Running unit tests ...

[strallc:1012867] *** Process received signal ***
[strallc:1012867] Signal: Floating point exception (8)
[strallc:1012867] Signal code: Invalid floating point operation (7)
[strallc:1012867] Failing at address: 0x7fa726348120
[strallc:1012867] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa72ce42520]
[strallc:1012867] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa726348120]
[strallc:1012867] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa7262c8c1a]
[strallc:1012867] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa7263683e3]
[strallc:1012867] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa726064a13]
[strallc:1012867] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa726120ce5]
[strallc:1012867] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa727ef12c3]
[strallc:1012867] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa727efa7f9]
[strallc:1012867] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa727e9b628]
[strallc:1012867] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa727e9ec2d]
[strallc:1012867] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa727e9eea9]
[strallc:1012867] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa72d596d23]
[strallc:1012867] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa72df4048f]
[strallc:1012867] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa72df4fd75]
[strallc:1012867] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa736987da5]
[strallc:1012867] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa736988285]
[strallc:1012867] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55a2983f9b82]
[strallc:1012867] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa73682d1cb]
[strallc:1012867] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa736833183]
[strallc:1012867] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa736835093]
[strallc:1012867] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa736835c57]
[strallc:1012867] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55a2983f73df]
[strallc:1012867] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa72ce29d90]
[strallc:1012867] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa72ce29e40]
[strallc:1012867] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55a2983f74d5]
[strallc:1012867] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 19 05:21 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runElementUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.25e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (6.6e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.69e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.64e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (9.72e-06 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.38e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.34e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.23e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9.16e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.05e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.31e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.33e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (4.98e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.45e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000154 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000171 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.4e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.81e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.83e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.58e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.6e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000125 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.17e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.06e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.51e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.2e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.16e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (2.75e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.64e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (1.85e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (1.97e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (7.87e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (2.83e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.22e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.87e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.05e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.41e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.03e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (2.83e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.59e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.72e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.73e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6e-05 sec)
[strallc:1012873] *** Process received signal ***
[strallc:1012873] Signal: Floating point exception (8)
[strallc:1012873] Signal code: Invalid floating point operation (7)
[strallc:1012873] Failing at address: 0x7f98f5948120
[strallc:1012873] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9905242520]
[strallc:1012873] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f98f5948120]
[strallc:1012873] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f98f58c8c1a]
[strallc:1012873] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f98f59683e3]
[strallc:1012873] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f98f5664a13]
[strallc:1012873] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f98f5720ce5]
[strallc:1012873] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f98f70f12c3]
[strallc:1012873] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f98f70fa7f9]
[strallc:1012873] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f98f709b628]
[strallc:1012873] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f98f709ec2d]
[strallc:1012873] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f98f709eea9]
[strallc:1012873] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f990584ed23]
[strallc:1012873] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9905d6d48f]
[strallc:1012873] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9905d7cd75]
[strallc:1012873] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9906019da5]
[strallc:1012873] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f990601a285]
[strallc:1012873] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5601803b79a8]
[strallc:1012873] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9905ec11cb]
[strallc:1012873] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9905ec7183]
[strallc:1012873] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9905ec9093]
[strallc:1012873] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9905ec9c57]
[strallc:1012873] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElementUnitTests(main+0x4f)[0x56018038de9f]
[strallc:1012873] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9905229d90]
[strallc:1012873] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9905229e40]
[strallc:1012873] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElementUnitTests(_start+0x25)[0x56018038df95]
[strallc:1012873] *** End of error message ***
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
"runElementUnitTests" end time: Dec 19 05:21 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.78e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000541 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000134 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (5.18e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.32e-05 sec)

Total Time: 0.000866 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 19 05:21 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runTensorNormUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.41e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000301 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000131 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000105 sec)

Total Time: 0.000656 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 19 05:21 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.71e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (3.1e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.94e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.8e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.14e-05 sec)

Total Time: 0.000145 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 19 05:21 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runThermostaticUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.59e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000157 sec)
[strallc:1012897] *** Process received signal ***
[strallc:1012897] Signal: Floating point exception (8)
[strallc:1012897] Signal code: Invalid floating point operation (7)
[strallc:1012897] Failing at address: 0x7f6929148120
[strallc:1012897] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f692fc42520]
[strallc:1012897] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6929148120]
[strallc:1012897] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f69290c8c1a]
[strallc:1012897] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f69291683e3]
[strallc:1012897] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6928e64a13]
[strallc:1012897] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6928f20ce5]
[strallc:1012897] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f692acf12c3]
[strallc:1012897] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f692acfa7f9]
[strallc:1012897] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f692ac9b628]
[strallc:1012897] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f692ac9ec2d]
[strallc:1012897] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f692ac9eea9]
[strallc:1012897] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6930d28d23]
[strallc:1012897] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6930da948f]
[strallc:1012897] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6930db8d75]
[strallc:1012897] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f69397ebda5]
[strallc:1012897] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f69397ec285]
[strallc:1012897] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x555c6c23bc68]
[strallc:1012897] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6930eb91cb]
[strallc:1012897] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6930ebf183]
[strallc:1012897] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6930ec1093]
[strallc:1012897] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6930ec1c57]
[strallc:1012897] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermostaticUnitTests(main+0x4f)[0x555c6c22b22f]
[strallc:1012897] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f692fc29d90]
[strallc:1012897] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f692fc29e40]
[strallc:1012897] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermostaticUnitTests(_start+0x25)[0x555c6c22b325]
[strallc:1012897] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 19 05:21 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runElastostaticUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.28e-06)

Running unit tests ...

[strallc:1012903] *** Process received signal ***
[strallc:1012903] Signal: Floating point exception (8)
[strallc:1012903] Signal code: Invalid floating point operation (7)
[strallc:1012903] Failing at address: 0x7f306df48120
[strallc:1012903] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3074a42520]
[strallc:1012903] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f306df48120]
[strallc:1012903] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f306dec8c1a]
[strallc:1012903] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f306df683e3]
[strallc:1012903] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f306dc64a13]
[strallc:1012903] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f306dd20ce5]
[strallc:1012903] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f306faf12c3]
[strallc:1012903] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f306fafa7f9]
[strallc:1012903] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f306fa9b628]
[strallc:1012903] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f306fa9ec2d]
[strallc:1012903] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f306fa9eea9]
[strallc:1012903] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f30750afd23]
[strallc:1012903] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3075b7848f]
[strallc:1012903] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3075b87d75]
[strallc:1012903] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f307e51dda5]
[strallc:1012903] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f307e51e285]
[strallc:1012903] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x559202899323]
[strallc:1012903] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3075be01cb]
[strallc:1012903] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3075be6183]
[strallc:1012903] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3075be8093]
[strallc:1012903] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3075be8c57]
[strallc:1012903] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55920288911f]
[strallc:1012903] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3074a29d90]
[strallc:1012903] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3074a29e40]
[strallc:1012903] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticUnitTests(_start+0x25)[0x559202889215]
[strallc:1012903] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 19 05:21 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.86e-06)

Running unit tests ...

[strallc:1012909] *** Process received signal ***
[strallc:1012909] Signal: Floating point exception (8)
[strallc:1012909] Signal code: Invalid floating point operation (7)
[strallc:1012909] Failing at address: 0x7f7fa4f48120
[strallc:1012909] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7faba42520]
[strallc:1012909] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7fa4f48120]
[strallc:1012909] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7fa4ec8c1a]
[strallc:1012909] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7fa4f683e3]
[strallc:1012909] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7fa4c64a13]
[strallc:1012909] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7fa4d20ce5]
[strallc:1012909] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7fa6af12c3]
[strallc:1012909] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7fa6afa7f9]
[strallc:1012909] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7fa6a9b628]
[strallc:1012909] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7fa6a9ec2d]
[strallc:1012909] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7fa6a9eea9]
[strallc:1012909] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7fac196d23]
[strallc:1012909] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7facb2048f]
[strallc:1012909] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7facb2fd75]
[strallc:1012909] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7fb5567da5]
[strallc:1012909] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7fb5568285]
[strallc:1012909] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x556062613273]
[strallc:1012909] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7fb540d1cb]
[strallc:1012909] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7fb5413183]
[strallc:1012909] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7fb5415093]
[strallc:1012909] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7fb5415c57]
[strallc:1012909] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5560625fe95f]
[strallc:1012909] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7faba29d90]
[strallc:1012909] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7faba29e40]
[strallc:1012909] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5560625fea55]
[strallc:1012909] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 19 05:21 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runThermoelasticUnitTests" start time: Dec 19 05:21 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.39e-06)

Running unit tests ...

[strallc:1012915] *** Process received signal ***
[strallc:1012915] Signal: Floating point exception (8)
[strallc:1012915] Signal code: Invalid floating point operation (7)
[strallc:1012915] Failing at address: 0x7fe00b748120
[strallc:1012915] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe012242520]
[strallc:1012915] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe00b748120]
[strallc:1012915] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe00b6c8c1a]
[strallc:1012915] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe00b7683e3]
[strallc:1012915] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe00b464a13]
[strallc:1012915] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe00b520ce5]
[strallc:1012915] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe00d2f12c3]
[strallc:1012915] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe00d2fa7f9]
[strallc:1012915] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe00d29b628]
[strallc:1012915] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe00d29ec2d]
[strallc:1012915] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe00d29eea9]
[strallc:1012915] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe012d96d23]
[strallc:1012915] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe01bd9448f]
[strallc:1012915] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe01bda3d75]
[strallc:1012915] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fe01be71540]
[strallc:1012915] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x561c897e5c89]
[strallc:1012915] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe01be401cb]
[strallc:1012915] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe01be46183]
[strallc:1012915] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe01be48093]
[strallc:1012915] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe01be48c57]
[strallc:1012915] [20] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x561c897e290f]
[strallc:1012915] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe012229d90]
[strallc:1012915] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe012229e40]
[strallc:1012915] [23] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x561c897e2a05]
[strallc:1012915] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 19 05:22 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runAugLagStressUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.35e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.3e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.26e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.99e-05 sec)
[strallc:1012921] *** Process received signal ***
[strallc:1012921] Signal: Floating point exception (8)
[strallc:1012921] Signal code: Invalid floating point operation (7)
[strallc:1012921] Failing at address: 0x7f1746548120
[strallc:1012921] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f174cc42520]
[strallc:1012921] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1746548120]
[strallc:1012921] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f17464c8c1a]
[strallc:1012921] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f17465683e3]
[strallc:1012921] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1746264a13]
[strallc:1012921] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1746320ce5]
[strallc:1012921] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f17476f12c3]
[strallc:1012921] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f17476fa7f9]
[strallc:1012921] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f174769b628]
[strallc:1012921] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f174769ec2d]
[strallc:1012921] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f174769eea9]
[strallc:1012921] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f174d796d23]
[strallc:1012921] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f174e49148f]
[strallc:1012921] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f174e4a0d75]
[strallc:1012921] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1756edcda5]
[strallc:1012921] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1756edd285]
[strallc:1012921] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x565181a84138]
[strallc:1012921] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f174e5e01cb]
[strallc:1012921] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f174e5e6183]
[strallc:1012921] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f174e5e8093]
[strallc:1012921] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f174e5e8c57]
[strallc:1012921] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressUnitTests(main+0x4f)[0x565181a7a79f]
[strallc:1012921] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f174cc29d90]
[strallc:1012921] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f174cc29e40]
[strallc:1012921] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressUnitTests(_start+0x25)[0x565181a7a895]
[strallc:1012921] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.16 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressUnitTests" end time: Dec 19 05:22 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runElectrostaticsUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.44e-06)

Running unit tests ...

[strallc:1012928] *** Process received signal ***
[strallc:1012928] Signal: Floating point exception (8)
[strallc:1012928] Signal code: Invalid floating point operation (7)
[strallc:1012928] Failing at address: 0x7f76b3348120
[strallc:1012928] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f76b9e42520]
[strallc:1012928] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f76b3348120]
[strallc:1012928] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f76b32c8c1a]
[strallc:1012928] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f76b33683e3]
[strallc:1012928] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f76b3064a13]
[strallc:1012928] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f76b3120ce5]
[strallc:1012928] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f76b4ef12c3]
[strallc:1012928] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f76b4efa7f9]
[strallc:1012928] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f76b4e9b628]
[strallc:1012928] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f76b4e9ec2d]
[strallc:1012928] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f76b4e9eea9]
[strallc:1012928] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f76ba996d23]
[strallc:1012928] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f76baf3248f]
[strallc:1012928] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f76baf41d75]
[strallc:1012928] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f76c3a5fda5]
[strallc:1012928] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f76c3a60285]
[strallc:1012928] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55bbae960748]
[strallc:1012928] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f76c3a2c1cb]
[strallc:1012928] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f76c3a32183]
[strallc:1012928] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f76c3a34093]
[strallc:1012928] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f76c3a34c57]
[strallc:1012928] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55bbae95b90f]
[strallc:1012928] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f76b9e29d90]
[strallc:1012928] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f76b9e29e40]
[strallc:1012928] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55bbae95ba05]
[strallc:1012928] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 19 05:22 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runElectroelasticUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.42e-07)

Running unit tests ...

[strallc:1012934] *** Process received signal ***
[strallc:1012934] Signal: Floating point exception (8)
[strallc:1012934] Signal code: Invalid floating point operation (7)
[strallc:1012934] Failing at address: 0x7f755cb48120
[strallc:1012934] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7563642520]
[strallc:1012934] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f755cb48120]
[strallc:1012934] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f755cac8c1a]
[strallc:1012934] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f755cb683e3]
[strallc:1012934] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f755c864a13]
[strallc:1012934] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f755c920ce5]
[strallc:1012934] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f755e6f12c3]
[strallc:1012934] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f755e6fa7f9]
[strallc:1012934] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f755e69b628]
[strallc:1012934] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f755e69ec2d]
[strallc:1012934] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f755e69eea9]
[strallc:1012934] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7563d96d23]
[strallc:1012934] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f756476a48f]
[strallc:1012934] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7564779d75]
[strallc:1012934] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f756d1adda5]
[strallc:1012934] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f756d1ae285]
[strallc:1012934] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55c1d98b5ed3]
[strallc:1012934] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f75648b91cb]
[strallc:1012934] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f75648bf183]
[strallc:1012934] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f75648c1093]
[strallc:1012934] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f75648c1c57]
[strallc:1012934] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55c1d98b3f5f]
[strallc:1012934] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7563629d90]
[strallc:1012934] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7563629e40]
[strallc:1012934] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55c1d98b4055]
[strallc:1012934] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 19 05:22 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.75e-06)

Running unit tests ...

[strallc:1012940] *** Process received signal ***
[strallc:1012940] Signal: Floating point exception (8)
[strallc:1012940] Signal code: Invalid floating point operation (7)
[strallc:1012940] Failing at address: 0x7f272fd48120
[strallc:1012940] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2736842520]
[strallc:1012940] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f272fd48120]
[strallc:1012940] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f272fcc8c1a]
[strallc:1012940] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f272fd683e3]
[strallc:1012940] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f272fa64a13]
[strallc:1012940] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f272fb20ce5]
[strallc:1012940] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f27318f12c3]
[strallc:1012940] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f27318fa7f9]
[strallc:1012940] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f273189b628]
[strallc:1012940] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f273189ec2d]
[strallc:1012940] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f273189eea9]
[strallc:1012940] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2736eafd23]
[strallc:1012940] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f273795848f]
[strallc:1012940] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2737967d75]
[strallc:1012940] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f27402fb540]
[strallc:1012940] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x562d1cd57562]
[strallc:1012940] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f27379e01cb]
[strallc:1012940] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f27379e6183]
[strallc:1012940] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f27379e8093]
[strallc:1012940] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f27379e8c57]
[strallc:1012940] [20] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x562d1cd5584f]
[strallc:1012940] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2736829d90]
[strallc:1012940] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2736829e40]
[strallc:1012940] [23] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x562d1cd55945]
[strallc:1012940] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 19 05:22 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.46e-06)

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
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000041 s

TachoSolver: Release
====================
[Passed] (0.00047 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000147 sec)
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
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000004 s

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
[Passed] (0.000133 sec)
[strallc:1012946] *** Process received signal ***
[strallc:1012946] Signal: Floating point exception (8)
[strallc:1012946] Signal code: Invalid floating point operation (7)
[strallc:1012946] Failing at address: 0x7f8eca348120
[strallc:1012946] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8ed0642520]
[strallc:1012946] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8eca348120]
[strallc:1012946] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8eca2c8c1a]
[strallc:1012946] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8eca3683e3]
[strallc:1012946] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8eca064a13]
[strallc:1012946] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8eca120ce5]
[strallc:1012946] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8ecb4f12c3]
[strallc:1012946] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8ecb4fa7f9]
[strallc:1012946] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8ecb49b628]
[strallc:1012946] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8ecb49ec2d]
[strallc:1012946] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8ecb49eea9]
[strallc:1012946] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8ed0d96d23]
[strallc:1012946] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8ed245048f]
[strallc:1012946] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8ed245fd75]
[strallc:1012946] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8edade6da5]
[strallc:1012946] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8edade7285]
[strallc:1012946] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55e38e749b56]
[strallc:1012946] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8ed182a1cb]
[strallc:1012946] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8ed1830183]
[strallc:1012946] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8ed1832093]
[strallc:1012946] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8ed1832c57]
[strallc:1012946] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55e38e73bfff]
[strallc:1012946] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8ed0629d90]
[strallc:1012946] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8ed0629e40]
[strallc:1012946] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55e38e73c0f5]
[strallc:1012946] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 19 05:22 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000202 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.8e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00011 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.33e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.44e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.21e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.05e-05 sec)
[strallc:1012952] *** Process received signal ***
[strallc:1012952] Signal: Floating point exception (8)
[strallc:1012952] Signal code: Invalid floating point operation (7)
[strallc:1012952] Failing at address: 0x7f63f4948120
[strallc:1012952] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f63fb042520]
[strallc:1012952] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f63f4948120]
[strallc:1012952] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f63f48c8c1a]
[strallc:1012952] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f63f49683e3]
[strallc:1012952] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f63f4664a13]
[strallc:1012952] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f63f4720ce5]
[strallc:1012952] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f63f5af12c3]
[strallc:1012952] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f63f5afa7f9]
[strallc:1012952] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f63f5a9b628]
[strallc:1012952] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f63f5a9ec2d]
[strallc:1012952] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f63f5a9eea9]
[strallc:1012952] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f63fb796d23]
[strallc:1012952] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f640519548f]
[strallc:1012952] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f64051a4d75]
[strallc:1012952] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6405204da5]
[strallc:1012952] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6405205285]
[strallc:1012952] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55ef77992ca8]
[strallc:1012952] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f63fc8b91cb]
[strallc:1012952] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f63fc8bf183]
[strallc:1012952] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f63fc8c1093]
[strallc:1012952] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f63fc8c1c57]
[strallc:1012952] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55ef77989e1f]
[strallc:1012952] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f63fb029d90]
[strallc:1012952] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f63fb029e40]
[strallc:1012952] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55ef77989f15]
[strallc:1012952] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 19 05:22 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.11e-06)

Running unit tests ...

[strallc:1012958] *** Process received signal ***
[strallc:1012958] Signal: Floating point exception (8)
[strallc:1012958] Signal code: Invalid floating point operation (7)
[strallc:1012958] Failing at address: 0x7f2d44f48120
[strallc:1012958] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2d4b642520]
[strallc:1012958] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2d44f48120]
[strallc:1012958] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2d44ec8c1a]
[strallc:1012958] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2d44f683e3]
[strallc:1012958] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2d44c64a13]
[strallc:1012958] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2d44d20ce5]
[strallc:1012958] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2d460f12c3]
[strallc:1012958] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2d460fa7f9]
[strallc:1012958] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2d4609b628]
[strallc:1012958] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2d4609ec2d]
[strallc:1012958] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2d4609eea9]
[strallc:1012958] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2d4c196d23]
[strallc:1012958] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2d4ce7248f]
[strallc:1012958] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2d4ce81d75]
[strallc:1012958] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2d5593dda5]
[strallc:1012958] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2d5593e285]
[strallc:1012958] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55e01d29c80f]
[strallc:1012958] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2d557e31cb]
[strallc:1012958] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2d557e9183]
[strallc:1012958] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2d557eb093]
[strallc:1012958] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2d557ebc57]
[strallc:1012958] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55e01d298d5f]
[strallc:1012958] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2d4b629d90]
[strallc:1012958] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2d4b629e40]
[strallc:1012958] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55e01d298e55]
[strallc:1012958] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 19 05:22 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.81e-06)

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
             time for copying A into supernodes:                0.000033 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000038 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000005 s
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
[Passed] (0.0077 sec)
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
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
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
[Passed] (0.00472 sec)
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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000060 s
             total time spent:                                  0.000067 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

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
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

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
             time for copying A into supernodes:                0.000004 s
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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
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
[Passed] (0.00388 sec)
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
             total time spent:                                  0.000008 s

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
             time for copying A into supernodes:                0.000004 s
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
[Passed] (0.00387 sec)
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
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000033 s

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

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000023 s
             total time spent:                                  0.000030 s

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
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.732156e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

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
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.245823e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000034 s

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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.544341e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.254950e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000024 s
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000042 s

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
             time for copying A into supernodes:                0.000006 s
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

Total Time: 0.065 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 19 05:22 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.34e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.32e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.4e-05 sec)
[strallc:1012970] *** Process received signal ***
[strallc:1012970] Signal: Floating point exception (8)
[strallc:1012970] Signal code: Invalid floating point operation (7)
[strallc:1012970] Failing at address: 0x7f469d948120
[strallc:1012970] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f46a4442520]
[strallc:1012970] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f469d948120]
[strallc:1012970] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f469d8c8c1a]
[strallc:1012970] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f469d9683e3]
[strallc:1012970] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f469d664a13]
[strallc:1012970] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f469d720ce5]
[strallc:1012970] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f469f4f12c3]
[strallc:1012970] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f469f4fa7f9]
[strallc:1012970] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f469f49b628]
[strallc:1012970] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f469f49ec2d]
[strallc:1012970] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f469f49eea9]
[strallc:1012970] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f46a4aafd23]
[strallc:1012970] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f46a555848f]
[strallc:1012970] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f46a5567d75]
[strallc:1012970] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f46adefdda5]
[strallc:1012970] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f46adefe285]
[strallc:1012970] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x559937fac5cb]
[strallc:1012970] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f46a55e01cb]
[strallc:1012970] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f46a55e6183]
[strallc:1012970] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f46a55e8093]
[strallc:1012970] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f46a55e8c57]
[strallc:1012970] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x559937f9c29f]
[strallc:1012970] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f46a4429d90]
[strallc:1012970] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f46a4429e40]
[strallc:1012970] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x559937f9c395]
[strallc:1012970] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 19 05:22 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.56e-06)

Running unit tests ...

[strallc:1012976] *** Process received signal ***
[strallc:1012976] Signal: Floating point exception (8)
[strallc:1012976] Signal code: Invalid floating point operation (7)
[strallc:1012976] Failing at address: 0x7f4cf8348120
[strallc:1012976] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4cfee42520]
[strallc:1012976] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4cf8348120]
[strallc:1012976] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4cf82c8c1a]
[strallc:1012976] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4cf83683e3]
[strallc:1012976] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4cf8064a13]
[strallc:1012976] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4cf8120ce5]
[strallc:1012976] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4cf9ef12c3]
[strallc:1012976] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4cf9efa7f9]
[strallc:1012976] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4cf9e9b628]
[strallc:1012976] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4cf9e9ec2d]
[strallc:1012976] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4cf9e9eea9]
[strallc:1012976] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4cff996d23]
[strallc:1012976] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4d089b848f]
[strallc:1012976] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4d089c7d75]
[strallc:1012976] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4d08a97da5]
[strallc:1012976] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4d08a98285]
[strallc:1012976] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x565281d23828]
[strallc:1012976] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4d08a641cb]
[strallc:1012976] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4d08a6a183]
[strallc:1012976] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4d08a6c093]
[strallc:1012976] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4d08a6cc57]
[strallc:1012976] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x565281d05b2f]
[strallc:1012976] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4cfee29d90]
[strallc:1012976] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4cfee29e40]
[strallc:1012976] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x565281d05c25]
[strallc:1012976] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 19 05:22 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

[strallc:1012982] *** Process received signal ***
[strallc:1012982] Signal: Floating point exception (8)
[strallc:1012982] Signal code: Invalid floating point operation (7)
[strallc:1012982] Failing at address: 0x7fa4e8148120
[strallc:1012982] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa4ee842520]
[strallc:1012982] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa4e8148120]
[strallc:1012982] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa4e80c8c1a]
[strallc:1012982] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa4e81683e3]
[strallc:1012982] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa4e7e64a13]
[strallc:1012982] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-7asdy6vfurpkp2ybxcxy7m5kahur2n2d/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa4e7f20ce5]
[strallc:1012982] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa4e92f12c3]
[strallc:1012982] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa4e92fa7f9]
[strallc:1012982] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa4e929b628]
[strallc:1012982] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa4e929ec2d]
[strallc:1012982] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-orl5v7nzoc3h7zvi423fnu2gyjzpkknp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa4e929eea9]
[strallc:1012982] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa4ef996d23]
[strallc:1012982] [12] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa4f003948f]
[strallc:1012982] [13] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa4f0048d75]
[strallc:1012982] [14] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa4f8b68da5]
[strallc:1012982] [15] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa4f8b69285]
[strallc:1012982] [16] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x564f7962c033]
[strallc:1012982] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa4f8a0e1cb]
[strallc:1012982] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa4f8a14183]
[strallc:1012982] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa4f8a16093]
[strallc:1012982] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-fbmomfen4sorlm45bgwojv64s5r54xr6/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa4f8a16c57]
[strallc:1012982] [21] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x564f79623bef]
[strallc:1012982] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa4ee829d90]
[strallc:1012982] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa4ee829e40]
[strallc:1012982] [24] /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x564f79623ce5]
[strallc:1012982] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 19 05:22 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runTachoSolverUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.03e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.148e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.891e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000062 s

ExternalInterface:: factorize time 7.7972e-05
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

tacho:: solve time (10) = 0.000222266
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

tacho:: solve time (10) = 0.000174881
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

ExternalInterface:: analyze time 1.1566e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.636e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000039 s

ExternalInterface:: factorize time 5.4531e-05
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

tacho:: solve time (10) = 0.00017916
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000007 s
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

tacho:: solve time (10) = 0.000179576
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00112 sec)

Total Time: 0.00119 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 19 05:22 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-45nx4kzy6c6rmottx3ydxogoqadwcbc6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests
"runMeshMapUnitTests" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.11e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0111 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00656 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00285 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00111 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00551 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.26e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.92e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00361 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00353 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00337 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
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
 [FAILED]  (0.00121 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00377 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00356 sec)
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
        = rel_err(1, 1) = 1.11022e-16
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 2.22045e-16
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
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00364 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.216 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.43 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.73 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[3582,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.97 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 19 05:22 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-ddjqi5b/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 19 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (9e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000109 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.7e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.6e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.8e-05 sec)

Total Time: 0.000633 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 19 05:22 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 19 05:22 MST
