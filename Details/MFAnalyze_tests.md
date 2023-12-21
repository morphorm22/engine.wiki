Start testing: Dec 21 05:22 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.68e-06)

Running unit tests ...

[strallc:1470406] *** Process received signal ***
[strallc:1470406] Signal: Floating point exception (8)
[strallc:1470406] Signal code: Invalid floating point operation (7)
[strallc:1470406] Failing at address: 0x7fda99f48120
[strallc:1470406] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdaa0a42520]
[strallc:1470406] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fda99f48120]
[strallc:1470406] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fda99ec8c1a]
[strallc:1470406] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fda99f683e3]
[strallc:1470406] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fda99c64a13]
[strallc:1470406] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fda99d20ce5]
[strallc:1470406] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fda9baf12c3]
[strallc:1470406] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fda9bafa7f9]
[strallc:1470406] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fda9ba9b628]
[strallc:1470406] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fda9ba9ec2d]
[strallc:1470406] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7fda9ba9eea9]
[strallc:1470406] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdaa1196d23]
[strallc:1470406] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdaa1b8948f]
[strallc:1470406] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdaa1b98d75]
[strallc:1470406] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdaaa5c4da5]
[strallc:1470406] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdaaa5c5285]
[strallc:1470406] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoMathHelpersUnitTests(+0x67796)[0x5566d0b24796]
[strallc:1470406] [17] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x5566d0b261ad]
[strallc:1470406] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdaa1cb91cb]
[strallc:1470406] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdaa1cbf183]
[strallc:1470406] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdaa1cc1093]
[strallc:1470406] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdaa1cc1c57]
[strallc:1470406] [22] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x5566d0afcb7f]
[strallc:1470406] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdaa0a29d90]
[strallc:1470406] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdaa0a29e40]
[strallc:1470406] [25] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x5566d0afcc75]
[strallc:1470406] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 21 05:22 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runBLASUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.85e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (6.06e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.38e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.48e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (4.93e-06 sec)
[strallc:1470412] *** Process received signal ***
[strallc:1470412] Signal: Floating point exception (8)
[strallc:1470412] Signal code: Invalid floating point operation (7)
[strallc:1470412] Failing at address: 0x7ffa01748120
[strallc:1470412] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffa10e42520]
[strallc:1470412] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffa01748120]
[strallc:1470412] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffa016c8c1a]
[strallc:1470412] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffa017683e3]
[strallc:1470412] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffa01464a13]
[strallc:1470412] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffa01520ce5]
[strallc:1470412] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffa022f12c3]
[strallc:1470412] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffa022fa7f9]
[strallc:1470412] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffa0229b628]
[strallc:1470412] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffa0229ec2d]
[strallc:1470412] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffa0229eea9]
[strallc:1470412] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffa11070d23]
[strallc:1470412] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffa1150148f]
[strallc:1470412] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffa11510d75]
[strallc:1470412] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ffa12099da5]
[strallc:1470412] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffa1209a285]
[strallc:1470412] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x562f5c611ca8]
[strallc:1470412] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffa120681cb]
[strallc:1470412] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffa1206e183]
[strallc:1470412] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffa12070093]
[strallc:1470412] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffa12070c57]
[strallc:1470412] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BLASUnitTests(main+0x4f)[0x562f5c60f9af]
[strallc:1470412] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffa10e29d90]
[strallc:1470412] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffa10e29e40]
[strallc:1470412] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BLASUnitTests(_start+0x25)[0x562f5c60faa5]
[strallc:1470412] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 21 05:22 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runElectroThermalUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

Running unit tests ...

[strallc:1470418] *** Process received signal ***
[strallc:1470418] Signal: Floating point exception (8)
[strallc:1470418] Signal code: Invalid floating point operation (7)
[strallc:1470418] Failing at address: 0x7f0330748120
[strallc:1470418] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0337242520]
[strallc:1470418] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0330748120]
[strallc:1470418] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f03306c8c1a]
[strallc:1470418] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f03307683e3]
[strallc:1470418] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0330464a13]
[strallc:1470418] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0330520ce5]
[strallc:1470418] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f03322f12c3]
[strallc:1470418] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f03322fa7f9]
[strallc:1470418] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f033229b628]
[strallc:1470418] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f033229ec2d]
[strallc:1470418] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f033229eea9]
[strallc:1470418] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f03378afd23]
[strallc:1470418] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f033833648f]
[strallc:1470418] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0338345d75]
[strallc:1470418] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0340cc5da5]
[strallc:1470418] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0340cc6285]
[strallc:1470418] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5568fd630712]
[strallc:1470418] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f03383e01cb]
[strallc:1470418] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f03383e6183]
[strallc:1470418] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f03383e8093]
[strallc:1470418] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f03383e8c57]
[strallc:1470418] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5568fd62e44f]
[strallc:1470418] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0337229d90]
[strallc:1470418] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0337229e40]
[strallc:1470418] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5568fd62e545]
[strallc:1470418] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 21 05:22 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.04e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000298 sec)
[strallc:1470424] *** Process received signal ***
[strallc:1470424] Signal: Floating point exception (8)
[strallc:1470424] Signal code: Invalid floating point operation (7)
[strallc:1470424] Failing at address: 0x7f8edb348120
[strallc:1470424] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8ee1e42520]
[strallc:1470424] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8edb348120]
[strallc:1470424] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8edb2c8c1a]
[strallc:1470424] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8edb3683e3]
[strallc:1470424] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8edb064a13]
[strallc:1470424] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8edb120ce5]
[strallc:1470424] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8edcef12c3]
[strallc:1470424] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8edcefa7f9]
[strallc:1470424] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8edce9b628]
[strallc:1470424] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8edce9ec2d]
[strallc:1470424] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8edce9eea9]
[strallc:1470424] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8ee24afd23]
[strallc:1470424] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8ee2f3448f]
[strallc:1470424] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8ee2f43d75]
[strallc:1470424] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8eeb8c3da5]
[strallc:1470424] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8eeb8c4285]
[strallc:1470424] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x557fc9f23d6e]
[strallc:1470424] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8ee2fe01cb]
[strallc:1470424] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8ee2fe6183]
[strallc:1470424] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8ee2fe8093]
[strallc:1470424] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8ee2fe8c57]
[strallc:1470424] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x557fc9f1f8df]
[strallc:1470424] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8ee1e29d90]
[strallc:1470424] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8ee1e29e40]
[strallc:1470424] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x557fc9f1f9d5]
[strallc:1470424] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 21 05:22 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.84e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000139 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (9.79e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.37e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.96e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.11e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.93e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.92e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.01e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.92e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.2e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000152 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.61e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.99e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.77e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.95e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.95e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.59e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.04e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.6e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.53e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.46e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.46e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.43e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.43e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.46e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.42e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.42e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.39e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.42e-05 sec)

Total Time: 0.0018 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 21 05:22 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000192 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.32e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000161 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00139 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.00013 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00123 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000116 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000311 sec)

Total Time: 0.0037 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 21 05:22 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runMaterialBasisUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.45e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000375 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000128 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000114 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000126 sec)

Total Time: 0.000887 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.20 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 21 05:22 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runReadDataUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (7.82e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.34e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.13e-05 sec)
[strallc:1470448] *** Process received signal ***
[strallc:1470448] Signal: Floating point exception (8)
[strallc:1470448] Signal code: Invalid floating point operation (7)
[strallc:1470448] Failing at address: 0x7fd4cfb48120
[strallc:1470448] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd4d6642520]
[strallc:1470448] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd4cfb48120]
[strallc:1470448] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd4cfac8c1a]
[strallc:1470448] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd4cfb683e3]
[strallc:1470448] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd4cf864a13]
[strallc:1470448] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd4cf920ce5]
[strallc:1470448] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd4d16f12c3]
[strallc:1470448] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd4d16fa7f9]
[strallc:1470448] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd4d169b628]
[strallc:1470448] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd4d169ec2d]
[strallc:1470448] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd4d169eea9]
[strallc:1470448] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd4d6d96d23]
[strallc:1470448] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd4d771d48f]
[strallc:1470448] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd4d772cd75]
[strallc:1470448] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd4e002fda5]
[strallc:1470448] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd4e0030285]
[strallc:1470448] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x556f463fb927]
[strallc:1470448] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd4dfffc1cb]
[strallc:1470448] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd4e0002183]
[strallc:1470448] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd4e0004093]
[strallc:1470448] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd4e0004c57]
[strallc:1470448] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ReadDataUnitTests(main+0x4f)[0x556f463f757f]
[strallc:1470448] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd4d6629d90]
[strallc:1470448] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd4d6629e40]
[strallc:1470448] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ReadDataUnitTests(_start+0x25)[0x556f463f7675]
[strallc:1470448] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 21 05:22 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

[strallc:1470454] *** Process received signal ***
[strallc:1470454] Signal: Floating point exception (8)
[strallc:1470454] Signal code: Invalid floating point operation (7)
[strallc:1470454] Failing at address: 0x7f8edc748120
[strallc:1470454] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8ee3242520]
[strallc:1470454] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8edc748120]
[strallc:1470454] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8edc6c8c1a]
[strallc:1470454] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8edc7683e3]
[strallc:1470454] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8edc464a13]
[strallc:1470454] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8edc520ce5]
[strallc:1470454] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8ede2f12c3]
[strallc:1470454] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8ede2fa7f9]
[strallc:1470454] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8ede29b628]
[strallc:1470454] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8ede29ec2d]
[strallc:1470454] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8ede29eea9]
[strallc:1470454] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8ee38afd23]
[strallc:1470454] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8ee437848f]
[strallc:1470454] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8ee4387d75]
[strallc:1470454] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8eecd21da5]
[strallc:1470454] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8eecd22285]
[strallc:1470454] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55b0740deb82]
[strallc:1470454] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8ee43e01cb]
[strallc:1470454] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8ee43e6183]
[strallc:1470454] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8ee43e8093]
[strallc:1470454] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8ee43e8c57]
[strallc:1470454] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55b0740dc3df]
[strallc:1470454] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8ee3229d90]
[strallc:1470454] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8ee3229e40]
[strallc:1470454] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55b0740dc4d5]
[strallc:1470454] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 21 05:22 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runElementUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.41e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.99e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.94e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.25e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.07e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.23e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.33e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.89e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.15e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (4.36e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (3.17e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (5.12e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.52e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.92e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000184 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000189 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (3.23e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (5.05e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.83e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (6.43e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (4.48e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000183 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.99e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.23e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (4.95e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (4.09e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (1.03e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (5.25e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (9.94e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.88e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (4.18e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.26e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (5.58e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.73e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.87e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.01e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (4.48e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.58e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (5.5e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.7e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (5.73e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.43e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (9.02e-05 sec)
[strallc:1470460] *** Process received signal ***
[strallc:1470460] Signal: Floating point exception (8)
[strallc:1470460] Signal code: Invalid floating point operation (7)
[strallc:1470460] Failing at address: 0x7f198cf48120
[strallc:1470460] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f199c842520]
[strallc:1470460] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f198cf48120]
[strallc:1470460] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f198cec8c1a]
[strallc:1470460] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f198cf683e3]
[strallc:1470460] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f198cc64a13]
[strallc:1470460] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f198cd20ce5]
[strallc:1470460] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f198e6f12c3]
[strallc:1470460] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f198e6fa7f9]
[strallc:1470460] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f198e69b628]
[strallc:1470460] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f198e69ec2d]
[strallc:1470460] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f198e69eea9]
[strallc:1470460] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f199ce70d23]
[strallc:1470460] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f199d3c748f]
[strallc:1470460] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f199d3d6d75]
[strallc:1470460] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f199d75ada5]
[strallc:1470460] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f199d75b285]
[strallc:1470460] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x562f3df039a8]
[strallc:1470460] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f199d6021cb]
[strallc:1470460] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f199d608183]
[strallc:1470460] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f199d60a093]
[strallc:1470460] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f199d60ac57]
[strallc:1470460] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElementUnitTests(main+0x4f)[0x562f3ded9e9f]
[strallc:1470460] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f199c829d90]
[strallc:1470460] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f199c829e40]
[strallc:1470460] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElementUnitTests(_start+0x25)[0x562f3ded9f95]
[strallc:1470460] *** End of error message ***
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
"runElementUnitTests" end time: Dec 21 05:22 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000369 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (8.5e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (3.48e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (8.64e-06 sec)

Total Time: 0.00061 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 21 05:22 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runTensorNormUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.1e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000237 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (7.88e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.07e-05 sec)

Total Time: 0.000475 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 21 05:22 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.96e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.04e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.71e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.84e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.77e-06 sec)

Total Time: 0.000126 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 21 05:22 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runThermostaticUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.72e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000175 sec)
[strallc:1470484] *** Process received signal ***
[strallc:1470484] Signal: Floating point exception (8)
[strallc:1470484] Signal code: Invalid floating point operation (7)
[strallc:1470484] Failing at address: 0x7fc35a748120
[strallc:1470484] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc361242520]
[strallc:1470484] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc35a748120]
[strallc:1470484] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc35a6c8c1a]
[strallc:1470484] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc35a7683e3]
[strallc:1470484] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc35a464a13]
[strallc:1470484] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc35a520ce5]
[strallc:1470484] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc35c2f12c3]
[strallc:1470484] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc35c2fa7f9]
[strallc:1470484] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc35c29b628]
[strallc:1470484] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc35c29ec2d]
[strallc:1470484] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc35c29eea9]
[strallc:1470484] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc362314d23]
[strallc:1470484] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc36238948f]
[strallc:1470484] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc362398d75]
[strallc:1470484] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc36add4da5]
[strallc:1470484] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc36add5285]
[strallc:1470484] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56311e369c68]
[strallc:1470484] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc3624b91cb]
[strallc:1470484] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc3624bf183]
[strallc:1470484] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc3624c1093]
[strallc:1470484] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc3624c1c57]
[strallc:1470484] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermostaticUnitTests(main+0x4f)[0x56311e35922f]
[strallc:1470484] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc361229d90]
[strallc:1470484] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc361229e40]
[strallc:1470484] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermostaticUnitTests(_start+0x25)[0x56311e359325]
[strallc:1470484] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 21 05:22 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runElastostaticUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.3e-06)

Running unit tests ...

[strallc:1470490] *** Process received signal ***
[strallc:1470490] Signal: Floating point exception (8)
[strallc:1470490] Signal code: Invalid floating point operation (7)
[strallc:1470490] Failing at address: 0x7ff1d1948120
[strallc:1470490] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff1d8442520]
[strallc:1470490] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff1d1948120]
[strallc:1470490] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff1d18c8c1a]
[strallc:1470490] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff1d19683e3]
[strallc:1470490] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff1d1664a13]
[strallc:1470490] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff1d1720ce5]
[strallc:1470490] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff1d34f12c3]
[strallc:1470490] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff1d34fa7f9]
[strallc:1470490] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff1d349b628]
[strallc:1470490] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff1d349ec2d]
[strallc:1470490] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff1d349eea9]
[strallc:1470490] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff1d8f96d23]
[strallc:1470490] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff1d953248f]
[strallc:1470490] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff1d9541d75]
[strallc:1470490] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff1e206bda5]
[strallc:1470490] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff1e206c285]
[strallc:1470490] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x56081939b323]
[strallc:1470490] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff1e20381cb]
[strallc:1470490] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff1e203e183]
[strallc:1470490] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff1e2040093]
[strallc:1470490] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff1e2040c57]
[strallc:1470490] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticUnitTests(main+0x4f)[0x56081938b11f]
[strallc:1470490] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff1d8429d90]
[strallc:1470490] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff1d8429e40]
[strallc:1470490] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticUnitTests(_start+0x25)[0x56081938b215]
[strallc:1470490] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 21 05:22 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.92e-06)

Running unit tests ...

[strallc:1470496] *** Process received signal ***
[strallc:1470496] Signal: Floating point exception (8)
[strallc:1470496] Signal code: Invalid floating point operation (7)
[strallc:1470496] Failing at address: 0x7f057cd48120
[strallc:1470496] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0583842520]
[strallc:1470496] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f057cd48120]
[strallc:1470496] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f057ccc8c1a]
[strallc:1470496] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f057cd683e3]
[strallc:1470496] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f057ca64a13]
[strallc:1470496] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f057cb20ce5]
[strallc:1470496] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f057e8f12c3]
[strallc:1470496] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f057e8fa7f9]
[strallc:1470496] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f057e89b628]
[strallc:1470496] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f057e89ec2d]
[strallc:1470496] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f057e89eea9]
[strallc:1470496] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0583eafd23]
[strallc:1470496] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f058495848f]
[strallc:1470496] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0584967d75]
[strallc:1470496] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f058d2ecda5]
[strallc:1470496] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f058d2ed285]
[strallc:1470496] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x564881cce273]
[strallc:1470496] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f05849e01cb]
[strallc:1470496] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f05849e6183]
[strallc:1470496] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f05849e8093]
[strallc:1470496] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f05849e8c57]
[strallc:1470496] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x564881cb995f]
[strallc:1470496] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0583829d90]
[strallc:1470496] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0583829e40]
[strallc:1470496] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x564881cb9a55]
[strallc:1470496] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 21 05:22 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runThermoelasticUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:1470502] *** Process received signal ***
[strallc:1470502] Signal: Floating point exception (8)
[strallc:1470502] Signal code: Invalid floating point operation (7)
[strallc:1470502] Failing at address: 0x7f60e8b48120
[strallc:1470502] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f60ef642520]
[strallc:1470502] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f60e8b48120]
[strallc:1470502] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f60e8ac8c1a]
[strallc:1470502] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f60e8b683e3]
[strallc:1470502] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f60e8864a13]
[strallc:1470502] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f60e8920ce5]
[strallc:1470502] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f60ea6f12c3]
[strallc:1470502] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f60ea6fa7f9]
[strallc:1470502] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f60ea69b628]
[strallc:1470502] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f60ea69ec2d]
[strallc:1470502] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f60ea69eea9]
[strallc:1470502] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f60f0196d23]
[strallc:1470502] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f60f91b348f]
[strallc:1470502] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f60f91c2d75]
[strallc:1470502] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f60f9290540]
[strallc:1470502] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55f88728bc89]
[strallc:1470502] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f60f925f1cb]
[strallc:1470502] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f60f9265183]
[strallc:1470502] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f60f9267093]
[strallc:1470502] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f60f9267c57]
[strallc:1470502] [20] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55f88728890f]
[strallc:1470502] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f60ef629d90]
[strallc:1470502] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f60ef629e40]
[strallc:1470502] [23] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55f887288a05]
[strallc:1470502] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 21 05:22 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runAugLagStressUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.01e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.72e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.21e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.87e-05 sec)
[strallc:1470508] *** Process received signal ***
[strallc:1470508] Signal: Floating point exception (8)
[strallc:1470508] Signal code: Invalid floating point operation (7)
[strallc:1470508] Failing at address: 0x7f8651b48120
[strallc:1470508] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8658242520]
[strallc:1470508] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8651b48120]
[strallc:1470508] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8651ac8c1a]
[strallc:1470508] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8651b683e3]
[strallc:1470508] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8651864a13]
[strallc:1470508] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8651920ce5]
[strallc:1470508] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8652cf12c3]
[strallc:1470508] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8652cfa7f9]
[strallc:1470508] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8652c9b628]
[strallc:1470508] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8652c9ec2d]
[strallc:1470508] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8652c9eea9]
[strallc:1470508] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8658d67d23]
[strallc:1470508] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8658de848f]
[strallc:1470508] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8658df7d75]
[strallc:1470508] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8662410da5]
[strallc:1470508] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8662411285]
[strallc:1470508] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56333c8a3138]
[strallc:1470508] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f86623dd1cb]
[strallc:1470508] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f86623e3183]
[strallc:1470508] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f86623e5093]
[strallc:1470508] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f86623e5c57]
[strallc:1470508] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressUnitTests(main+0x4f)[0x56333c89979f]
[strallc:1470508] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8658229d90]
[strallc:1470508] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8658229e40]
[strallc:1470508] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressUnitTests(_start+0x25)[0x56333c899895]
[strallc:1470508] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 21 05:22 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runElectrostaticsUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.16e-06)

Running unit tests ...

[strallc:1470514] *** Process received signal ***
[strallc:1470514] Signal: Floating point exception (8)
[strallc:1470514] Signal code: Invalid floating point operation (7)
[strallc:1470514] Failing at address: 0x7fcae2548120
[strallc:1470514] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcae9042520]
[strallc:1470514] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcae2548120]
[strallc:1470514] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcae24c8c1a]
[strallc:1470514] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcae25683e3]
[strallc:1470514] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcae2264a13]
[strallc:1470514] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcae2320ce5]
[strallc:1470514] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcae40f12c3]
[strallc:1470514] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcae40fa7f9]
[strallc:1470514] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcae409b628]
[strallc:1470514] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcae409ec2d]
[strallc:1470514] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcae409eea9]
[strallc:1470514] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcae9b73d23]
[strallc:1470514] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcae9be848f]
[strallc:1470514] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcae9bf7d75]
[strallc:1470514] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcaf2c26da5]
[strallc:1470514] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcaf2c27285]
[strallc:1470514] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55bc9ed58748]
[strallc:1470514] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcaf2bf31cb]
[strallc:1470514] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcaf2bf9183]
[strallc:1470514] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcaf2bfb093]
[strallc:1470514] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcaf2bfbc57]
[strallc:1470514] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55bc9ed5390f]
[strallc:1470514] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcae9029d90]
[strallc:1470514] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcae9029e40]
[strallc:1470514] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55bc9ed53a05]
[strallc:1470514] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 21 05:22 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runElectroelasticUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.11e-06)

Running unit tests ...

[strallc:1470520] *** Process received signal ***
[strallc:1470520] Signal: Floating point exception (8)
[strallc:1470520] Signal code: Invalid floating point operation (7)
[strallc:1470520] Failing at address: 0x7f277df48120
[strallc:1470520] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2784a42520]
[strallc:1470520] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f277df48120]
[strallc:1470520] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f277dec8c1a]
[strallc:1470520] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f277df683e3]
[strallc:1470520] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f277dc64a13]
[strallc:1470520] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f277dd20ce5]
[strallc:1470520] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f277faf12c3]
[strallc:1470520] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f277fafa7f9]
[strallc:1470520] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f277fa9b628]
[strallc:1470520] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f277fa9ec2d]
[strallc:1470520] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f277fa9eea9]
[strallc:1470520] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2785b23d23]
[strallc:1470520] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2785ba948f]
[strallc:1470520] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2785bb8d75]
[strallc:1470520] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f278e5e1da5]
[strallc:1470520] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f278e5e2285]
[strallc:1470520] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x561594020ed3]
[strallc:1470520] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2785cb91cb]
[strallc:1470520] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2785cbf183]
[strallc:1470520] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2785cc1093]
[strallc:1470520] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2785cc1c57]
[strallc:1470520] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x56159401ef5f]
[strallc:1470520] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2784a29d90]
[strallc:1470520] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2784a29e40]
[strallc:1470520] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x56159401f055]
[strallc:1470520] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 21 05:22 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.85e-06)

Running unit tests ...

[strallc:1470526] *** Process received signal ***
[strallc:1470526] Signal: Floating point exception (8)
[strallc:1470526] Signal code: Invalid floating point operation (7)
[strallc:1470526] Failing at address: 0x7f0ae7b48120
[strallc:1470526] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0aee642520]
[strallc:1470526] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0ae7b48120]
[strallc:1470526] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0ae7ac8c1a]
[strallc:1470526] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0ae7b683e3]
[strallc:1470526] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0ae7864a13]
[strallc:1470526] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0ae7920ce5]
[strallc:1470526] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0ae96f12c3]
[strallc:1470526] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0ae96fa7f9]
[strallc:1470526] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0ae969b628]
[strallc:1470526] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0ae969ec2d]
[strallc:1470526] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0ae969eea9]
[strallc:1470526] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0aef714d23]
[strallc:1470526] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0aef78948f]
[strallc:1470526] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0aef798d75]
[strallc:1470526] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f0af81d6540]
[strallc:1470526] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55d3378b6562]
[strallc:1470526] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0aef8b91cb]
[strallc:1470526] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0aef8bf183]
[strallc:1470526] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0aef8c1093]
[strallc:1470526] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0aef8c1c57]
[strallc:1470526] [20] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55d3378b484f]
[strallc:1470526] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0aee629d90]
[strallc:1470526] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0aee629e40]
[strallc:1470526] [23] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55d3378b4945]
[strallc:1470526] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 21 05:22 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.34e-06)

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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000039 s

TachoSolver: Release
====================
[Passed] (0.000548 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000167 sec)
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
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000005 s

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
[Passed] (0.000142 sec)
[strallc:1470532] *** Process received signal ***
[strallc:1470532] Signal: Floating point exception (8)
[strallc:1470532] Signal code: Invalid floating point operation (7)
[strallc:1470532] Failing at address: 0x7fa937d48120
[strallc:1470532] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa93e042520]
[strallc:1470532] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa937d48120]
[strallc:1470532] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa937cc8c1a]
[strallc:1470532] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa937d683e3]
[strallc:1470532] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa937a64a13]
[strallc:1470532] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa937b20ce5]
[strallc:1470532] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa938ef12c3]
[strallc:1470532] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa938efa7f9]
[strallc:1470532] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa938e9b628]
[strallc:1470532] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa938e9ec2d]
[strallc:1470532] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa938e9eea9]
[strallc:1470532] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa93f109d23]
[strallc:1470532] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa93f18a48f]
[strallc:1470532] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa93f199d75]
[strallc:1470532] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa948818da5]
[strallc:1470532] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa948819285]
[strallc:1470532] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x563bf3dbeb56]
[strallc:1470532] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa9487e51cb]
[strallc:1470532] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa9487eb183]
[strallc:1470532] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa9487ed093]
[strallc:1470532] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa9487edc57]
[strallc:1470532] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x563bf3db0fff]
[strallc:1470532] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa93e029d90]
[strallc:1470532] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa93e029e40]
[strallc:1470532] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x563bf3db10f5]
[strallc:1470532] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 21 05:22 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000198 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.56e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000111 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.08e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.4e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.07e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (1.98e-05 sec)
[strallc:1470538] *** Process received signal ***
[strallc:1470538] Signal: Floating point exception (8)
[strallc:1470538] Signal code: Invalid floating point operation (7)
[strallc:1470538] Failing at address: 0x7f3d00b48120
[strallc:1470538] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3d07242520]
[strallc:1470538] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3d00b48120]
[strallc:1470538] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3d00ac8c1a]
[strallc:1470538] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3d00b683e3]
[strallc:1470538] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3d00864a13]
[strallc:1470538] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3d00920ce5]
[strallc:1470538] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3d01cf12c3]
[strallc:1470538] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3d01cfa7f9]
[strallc:1470538] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3d01c9b628]
[strallc:1470538] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3d01c9ec2d]
[strallc:1470538] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3d01c9eea9]
[strallc:1470538] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3d07d67d23]
[strallc:1470538] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3d07de848f]
[strallc:1470538] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3d07df7d75]
[strallc:1470538] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3d11415da5]
[strallc:1470538] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3d11416285]
[strallc:1470538] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557df11c3ca8]
[strallc:1470538] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3d113e21cb]
[strallc:1470538] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3d113e8183]
[strallc:1470538] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3d113ea093]
[strallc:1470538] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3d113eac57]
[strallc:1470538] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x557df11bae1f]
[strallc:1470538] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3d07229d90]
[strallc:1470538] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3d07229e40]
[strallc:1470538] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x557df11baf15]
[strallc:1470538] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 21 05:22 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.83e-06)

Running unit tests ...

[strallc:1470544] *** Process received signal ***
[strallc:1470544] Signal: Floating point exception (8)
[strallc:1470544] Signal code: Invalid floating point operation (7)
[strallc:1470544] Failing at address: 0x7f739e348120
[strallc:1470544] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f73a4a42520]
[strallc:1470544] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f739e348120]
[strallc:1470544] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f739e2c8c1a]
[strallc:1470544] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f739e3683e3]
[strallc:1470544] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f739e064a13]
[strallc:1470544] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f739e120ce5]
[strallc:1470544] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f739f4f12c3]
[strallc:1470544] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f739f4fa7f9]
[strallc:1470544] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f739f49b628]
[strallc:1470544] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f739f49ec2d]
[strallc:1470544] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f739f49eea9]
[strallc:1470544] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f73a5196d23]
[strallc:1470544] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f73a5b4048f]
[strallc:1470544] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f73a5b4fd75]
[strallc:1470544] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f73aec2cda5]
[strallc:1470544] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f73aec2d285]
[strallc:1470544] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x5590b86e480f]
[strallc:1470544] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f73a62b91cb]
[strallc:1470544] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f73a62bf183]
[strallc:1470544] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f73a62c1093]
[strallc:1470544] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f73a62c1c57]
[strallc:1470544] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5590b86e0d5f]
[strallc:1470544] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f73a4a29d90]
[strallc:1470544] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f73a4a29e40]
[strallc:1470544] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5590b86e0e55]
[strallc:1470544] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 21 05:22 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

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
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000042 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000013 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00802 sec)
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
             total time spent:                                  0.000009 s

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
[Passed] (0.00434 sec)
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
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000088 s
             total time spent:                                  0.000105 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000027 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000063 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000060 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000062 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000032 s
             total time spent:                                  0.000041 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.385721e-13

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
             total time spent:                                  0.000031 s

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
[Passed] (0.0396 sec)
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
             total time spent:                                  0.000009 s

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
[Passed] (0.00404 sec)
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
[Passed] (0.00406 sec)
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
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             total time spent:                                  0.000033 s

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
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000007 s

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.503563e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.732156e-12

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.736815e-12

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.245823e-12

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
             total time spent:                                  0.000031 s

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
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.865833e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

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
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.853873e-12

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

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

Total Time: 0.0797 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.33 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 21 05:22 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.47e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.58e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.26e-05 sec)
[strallc:1470557] *** Process received signal ***
[strallc:1470557] Signal: Floating point exception (8)
[strallc:1470557] Signal code: Invalid floating point operation (7)
[strallc:1470557] Failing at address: 0x7f218c148120
[strallc:1470557] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2192c42520]
[strallc:1470557] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f218c148120]
[strallc:1470557] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f218c0c8c1a]
[strallc:1470557] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f218c1683e3]
[strallc:1470557] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f218be64a13]
[strallc:1470557] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f218bf20ce5]
[strallc:1470557] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f218dcf12c3]
[strallc:1470557] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f218dcfa7f9]
[strallc:1470557] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f218dc9b628]
[strallc:1470557] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f218dc9ec2d]
[strallc:1470557] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f218dc9eea9]
[strallc:1470557] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2193396d23]
[strallc:1470557] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2193d2048f]
[strallc:1470557] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2193d2fd75]
[strallc:1470557] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f219c75eda5]
[strallc:1470557] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f219c75f285]
[strallc:1470557] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55e8972f15cb]
[strallc:1470557] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f219c6041cb]
[strallc:1470557] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f219c60a183]
[strallc:1470557] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f219c60c093]
[strallc:1470557] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f219c60cc57]
[strallc:1470557] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55e8972e129f]
[strallc:1470557] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2192c29d90]
[strallc:1470557] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2192c29e40]
[strallc:1470557] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55e8972e1395]
[strallc:1470557] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 21 05:22 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.73e-06)

Running unit tests ...

[strallc:1470563] *** Process received signal ***
[strallc:1470563] Signal: Floating point exception (8)
[strallc:1470563] Signal code: Invalid floating point operation (7)
[strallc:1470563] Failing at address: 0x7fe8a5148120
[strallc:1470563] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe8abc42520]
[strallc:1470563] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe8a5148120]
[strallc:1470563] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe8a50c8c1a]
[strallc:1470563] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe8a51683e3]
[strallc:1470563] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe8a4e64a13]
[strallc:1470563] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe8a4f20ce5]
[strallc:1470563] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe8a6cf12c3]
[strallc:1470563] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe8a6cfa7f9]
[strallc:1470563] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe8a6c9b628]
[strallc:1470563] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe8a6c9ec2d]
[strallc:1470563] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe8a6c9eea9]
[strallc:1470563] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe8acd08d23]
[strallc:1470563] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe8acd8948f]
[strallc:1470563] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe8acd98d75]
[strallc:1470563] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe8b57ccda5]
[strallc:1470563] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe8b57cd285]
[strallc:1470563] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x556d6ea58828]
[strallc:1470563] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe8aceb91cb]
[strallc:1470563] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe8acebf183]
[strallc:1470563] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe8acec1093]
[strallc:1470563] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe8acec1c57]
[strallc:1470563] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x556d6ea3ab2f]
[strallc:1470563] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe8abc29d90]
[strallc:1470563] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe8abc29e40]
[strallc:1470563] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x556d6ea3ac25]
[strallc:1470563] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 21 05:22 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.09e-06)

Running unit tests ...

[strallc:1470569] *** Process received signal ***
[strallc:1470569] Signal: Floating point exception (8)
[strallc:1470569] Signal code: Invalid floating point operation (7)
[strallc:1470569] Failing at address: 0x7f039e748120
[strallc:1470569] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f03a4e42520]
[strallc:1470569] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f039e748120]
[strallc:1470569] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f039e6c8c1a]
[strallc:1470569] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f039e7683e3]
[strallc:1470569] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f039e464a13]
[strallc:1470569] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-pfydiebzaec27cfrd7bkkmdhx7b26ajb/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f039e520ce5]
[strallc:1470569] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f039f8f12c3]
[strallc:1470569] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f039f8fa7f9]
[strallc:1470569] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f039f89b628]
[strallc:1470569] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f039f89ec2d]
[strallc:1470569] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-bonrrenxfo6zkfz7xdeuuyvj3jxwi36m/lib/libnetcdf.so.19(nc__create+0x19)[0x7f039f89eea9]
[strallc:1470569] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libexodus.so.14(ex_create_int+0x83)[0x7f03a5985d23]
[strallc:1470569] [12] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f03a5f0148f]
[strallc:1470569] [13] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f03a5f10d75]
[strallc:1470569] [14] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f03af032da5]
[strallc:1470569] [15] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f03af033285]
[strallc:1470569] [16] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55add19b3033]
[strallc:1470569] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f03aefff1cb]
[strallc:1470569] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f03af005183]
[strallc:1470569] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f03af007093]
[strallc:1470569] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-7zltbrpmpibvtia5yei7f7ww5nyaldfp/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f03af007c57]
[strallc:1470569] [21] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55add19aabef]
[strallc:1470569] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f03a4e29d90]
[strallc:1470569] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f03a4e29e40]
[strallc:1470569] [24] /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55add19aace5]
[strallc:1470569] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 21 05:22 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runTachoSolverUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.04e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.2265e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.278e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000066 s

ExternalInterface:: factorize time 8.2689e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000042 s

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

tacho:: solve time (10) = 0.000229948
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000000 s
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

tacho:: solve time (10) = 0.000188897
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

ExternalInterface:: analyze time 1.0248e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.411e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000038 s

ExternalInterface:: factorize time 5.6538e-05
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

tacho:: solve time (10) = 0.000196242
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

tacho:: solve time (10) = 0.000173137
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00117 sec)

Total Time: 0.00124 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 21 05:22 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-diudmukudq2ew4rp6cwxjcnietcclmpi/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests
"runMeshMapUnitTests" start time: Dec 21 05:22 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.2e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0139 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00632 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00288 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00117 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00531 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.2e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.88e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00342 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00334 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00325 sec)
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
 [FAILED]  (0.00122 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00364 sec)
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
 [FAILED]  (0.00127 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00375 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.3 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[2410,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.56 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 21 05:23 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-j7ncilq/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 21 05:23 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (6e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (7e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000118 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.1e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.6e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.3e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000646 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 21 05:23 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 21 05:23 MST
