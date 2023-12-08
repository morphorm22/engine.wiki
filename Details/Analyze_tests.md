Start testing: Dec 08 04:16 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.93e-06)

Running unit tests ...

[strallc:2695895] *** Process received signal ***
[strallc:2695895] Signal: Floating point exception (8)
[strallc:2695895] Signal code: Invalid floating point operation (7)
[strallc:2695895] Failing at address: 0x7f4001d48120
[strallc:2695895] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4007042520]
[strallc:2695895] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4001d48120]
[strallc:2695895] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4001cc8c1a]
[strallc:2695895] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4001d683e3]
[strallc:2695895] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4001a64a13]
[strallc:2695895] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4001b20ce5]
[strallc:2695895] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f40020f02c3]
[strallc:2695895] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f40020f97f9]
[strallc:2695895] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f400209a628]
[strallc:2695895] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f400209dc2d]
[strallc:2695895] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f400209dea9]
[strallc:2695895] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4007b96d23]
[strallc:2695895] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4010bc048f]
[strallc:2695895] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4010bcfd75]
[strallc:2695895] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f4010ca0da5]
[strallc:2695895] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4010ca1285]
[strallc:2695895] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x55998ce78796]
[strallc:2695895] [17] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55998ce7a1ad]
[strallc:2695895] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4010c6d1cb]
[strallc:2695895] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4010c73183]
[strallc:2695895] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4010c75093]
[strallc:2695895] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4010c75c57]
[strallc:2695895] [22] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55998ce50b7f]
[strallc:2695895] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4007029d90]
[strallc:2695895] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4007029e40]
[strallc:2695895] [25] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55998ce50c75]
[strallc:2695895] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 08 04:16 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runBLASUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.76e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000142 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (5.06e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (3.22e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (1.33e-05 sec)
[strallc:2695902] *** Process received signal ***
[strallc:2695902] Signal: Floating point exception (8)
[strallc:2695902] Signal code: Invalid floating point operation (7)
[strallc:2695902] Failing at address: 0x7fa1c6f48120
[strallc:2695902] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa1d5e42520]
[strallc:2695902] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa1c6f48120]
[strallc:2695902] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa1c6ec8c1a]
[strallc:2695902] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa1c6f683e3]
[strallc:2695902] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa1c6c64a13]
[strallc:2695902] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa1c6d20ce5]
[strallc:2695902] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa1c72f02c3]
[strallc:2695902] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa1c72f97f9]
[strallc:2695902] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa1c729a628]
[strallc:2695902] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa1c729dc2d]
[strallc:2695902] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa1c729dea9]
[strallc:2695902] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa1d6080d23]
[strallc:2695902] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa1d65c848f]
[strallc:2695902] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa1d65d7d75]
[strallc:2695902] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa1d7167da5]
[strallc:2695902] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa1d7168285]
[strallc:2695902] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55f9e08e9ca8]
[strallc:2695902] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa1d71341cb]
[strallc:2695902] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa1d713a183]
[strallc:2695902] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa1d713c093]
[strallc:2695902] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa1d713cc57]
[strallc:2695902] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BLASUnitTests(main+0x4f)[0x55f9e08e79af]
[strallc:2695902] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa1d5e29d90]
[strallc:2695902] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa1d5e29e40]
[strallc:2695902] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BLASUnitTests(_start+0x25)[0x55f9e08e7aa5]
[strallc:2695902] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 08 04:16 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runElectroThermalUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.08e-06)

Running unit tests ...

[strallc:2695909] *** Process received signal ***
[strallc:2695909] Signal: Floating point exception (8)
[strallc:2695909] Signal code: Invalid floating point operation (7)
[strallc:2695909] Failing at address: 0x7f7037f48120
[strallc:2695909] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f703d242520]
[strallc:2695909] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7037f48120]
[strallc:2695909] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7037ec8c1a]
[strallc:2695909] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7037f683e3]
[strallc:2695909] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7037c64a13]
[strallc:2695909] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7037d20ce5]
[strallc:2695909] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f70382f02c3]
[strallc:2695909] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f70382f97f9]
[strallc:2695909] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f703829a628]
[strallc:2695909] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f703829dc2d]
[strallc:2695909] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f703829dea9]
[strallc:2695909] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f703d996d23]
[strallc:2695909] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f703e36a48f]
[strallc:2695909] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f703e379d75]
[strallc:2695909] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7046da8da5]
[strallc:2695909] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7046da9285]
[strallc:2695909] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x564579d51712]
[strallc:2695909] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f703e4b91cb]
[strallc:2695909] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f703e4bf183]
[strallc:2695909] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f703e4c1093]
[strallc:2695909] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f703e4c1c57]
[strallc:2695909] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x564579d4f44f]
[strallc:2695909] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f703d229d90]
[strallc:2695909] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f703d229e40]
[strallc:2695909] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x564579d4f545]
[strallc:2695909] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 08 04:16 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.39e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000659 sec)
[strallc:2695917] *** Process received signal ***
[strallc:2695917] Signal: Floating point exception (8)
[strallc:2695917] Signal code: Invalid floating point operation (7)
[strallc:2695917] Failing at address: 0x7ffb4c148120
[strallc:2695917] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffb51442520]
[strallc:2695917] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffb4c148120]
[strallc:2695917] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffb4c0c8c1a]
[strallc:2695917] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffb4c1683e3]
[strallc:2695917] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffb4be64a13]
[strallc:2695917] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffb4bf20ce5]
[strallc:2695917] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffb4c4f02c3]
[strallc:2695917] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffb4c4f97f9]
[strallc:2695917] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffb4c49a628]
[strallc:2695917] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffb4c49dc2d]
[strallc:2695917] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffb4c49dea9]
[strallc:2695917] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffb51f96d23]
[strallc:2695917] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffb5251248f]
[strallc:2695917] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffb52521d75]
[strallc:2695917] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ffb5b041da5]
[strallc:2695917] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffb5b042285]
[strallc:2695917] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x559efee45d6e]
[strallc:2695917] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffb5b00e1cb]
[strallc:2695917] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffb5b014183]
[strallc:2695917] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffb5b016093]
[strallc:2695917] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffb5b016c57]
[strallc:2695917] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x559efee418df]
[strallc:2695917] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffb51429d90]
[strallc:2695917] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffb51429e40]
[strallc:2695917] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x559efee419d5]
[strallc:2695917] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 08 04:16 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.85e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000295 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000205 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (6.41e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (0.000154 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (8.47e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (7.9e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.94e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (8.08e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (7.92e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (0.000105 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (0.000107 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.00038 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (0.00015 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (0.000136 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (0.00013 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (0.000137 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (0.000137 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (0.000126 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (0.000138 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (0.000126 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (0.000124 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (0.000122 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (0.000122 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (0.000121 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (0.000121 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (0.000121 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (0.00012 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (0.000122 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (0.000121 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (0.00012 sec)

Total Time: 0.00462 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 08 04:16 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.66e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000392 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (3.49e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000368 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00282 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.00023 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.0022 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000209 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000542 sec)

Total Time: 0.00707 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 08 04:16 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runMaterialBasisUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.85e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000558 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000198 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000174 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000191 sec)

Total Time: 0.0013 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 08 04:16 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runReadDataUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.79e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (6.39e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.51e-05 sec)
[strallc:2695945] *** Process received signal ***
[strallc:2695945] Signal: Floating point exception (8)
[strallc:2695945] Signal code: Invalid floating point operation (7)
[strallc:2695945] Failing at address: 0x7fcd88b48120
[strallc:2695945] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcd8e042520]
[strallc:2695945] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcd88b48120]
[strallc:2695945] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcd88ac8c1a]
[strallc:2695945] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcd88b683e3]
[strallc:2695945] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcd88864a13]
[strallc:2695945] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcd88920ce5]
[strallc:2695945] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcd88ef02c3]
[strallc:2695945] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcd88ef97f9]
[strallc:2695945] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcd88e9a628]
[strallc:2695945] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcd88e9dc2d]
[strallc:2695945] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcd88e9dea9]
[strallc:2695945] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcd8e6afd23]
[strallc:2695945] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcd8f15848f]
[strallc:2695945] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcd8f167d75]
[strallc:2695945] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcd979cdda5]
[strallc:2695945] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcd979ce285]
[strallc:2695945] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55881f5f1927]
[strallc:2695945] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcd8f1e01cb]
[strallc:2695945] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcd8f1e6183]
[strallc:2695945] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcd8f1e8093]
[strallc:2695945] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcd8f1e8c57]
[strallc:2695945] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ReadDataUnitTests(main+0x4f)[0x55881f5ed57f]
[strallc:2695945] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcd8e029d90]
[strallc:2695945] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcd8e029e40]
[strallc:2695945] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ReadDataUnitTests(_start+0x25)[0x55881f5ed675]
[strallc:2695945] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 08 04:16 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.08e-06)

Running unit tests ...

[strallc:2695952] *** Process received signal ***
[strallc:2695952] Signal: Floating point exception (8)
[strallc:2695952] Signal code: Invalid floating point operation (7)
[strallc:2695952] Failing at address: 0x7f1a12748120
[strallc:2695952] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1a17a42520]
[strallc:2695952] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1a12748120]
[strallc:2695952] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1a126c8c1a]
[strallc:2695952] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1a127683e3]
[strallc:2695952] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1a12464a13]
[strallc:2695952] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1a12520ce5]
[strallc:2695952] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1a12af02c3]
[strallc:2695952] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1a12af97f9]
[strallc:2695952] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1a12a9a628]
[strallc:2695952] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1a12a9dc2d]
[strallc:2695952] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1a12a9dea9]
[strallc:2695952] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1a18596d23]
[strallc:2695952] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1a215bc48f]
[strallc:2695952] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1a215cbd75]
[strallc:2695952] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1a2169cda5]
[strallc:2695952] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1a2169d285]
[strallc:2695952] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x55ae2659fb82]
[strallc:2695952] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1a216691cb]
[strallc:2695952] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1a2166f183]
[strallc:2695952] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1a21671093]
[strallc:2695952] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1a21671c57]
[strallc:2695952] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55ae2659d3df]
[strallc:2695952] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1a17a29d90]
[strallc:2695952] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1a17a29e40]
[strallc:2695952] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55ae2659d4d5]
[strallc:2695952] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   2.23 sec
----------------------------------------------------------
Test Failed.
"runPlatoSpatialModelUnitTests" end time: Dec 08 04:16 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runElementUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.77e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (4.81e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (4.2e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (4.06e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.36e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (3.13e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.53e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (6.05e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (4.11e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (4.37e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (3.33e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (5.09e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (6.95e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (7.34e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000229 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000241 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.92e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.11e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.61e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.85e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.6e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000177 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.36e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.09e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.67e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.21e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.53e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.2e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (7.64e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.68e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.74e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.24e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.2e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.32e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.76e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.64e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.19e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.46e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.89e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.22e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.92e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.3e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.52e-05 sec)
[strallc:2695959] *** Process received signal ***
[strallc:2695959] Signal: Floating point exception (8)
[strallc:2695959] Signal code: Invalid floating point operation (7)
[strallc:2695959] Failing at address: 0x7f5f1cb48120
[strallc:2695959] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5f2ae42520]
[strallc:2695959] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5f1cb48120]
[strallc:2695959] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5f1cac8c1a]
[strallc:2695959] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5f1cb683e3]
[strallc:2695959] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5f1c864a13]
[strallc:2695959] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5f1c920ce5]
[strallc:2695959] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5f1ceb52c3]
[strallc:2695959] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5f1cebe7f9]
[strallc:2695959] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5f1ce5f628]
[strallc:2695959] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5f1ce62c2d]
[strallc:2695959] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5f1ce62ea9]
[strallc:2695959] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5f2b092d23]
[strallc:2695959] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5f2b96748f]
[strallc:2695959] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5f2b976d75]
[strallc:2695959] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5f2bcfdda5]
[strallc:2695959] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5f2bcfe285]
[strallc:2695959] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559c1fde49a8]
[strallc:2695959] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5f2bba31cb]
[strallc:2695959] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5f2bba9183]
[strallc:2695959] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5f2bbab093]
[strallc:2695959] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5f2bbabc57]
[strallc:2695959] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElementUnitTests(main+0x4f)[0x559c1fdbae9f]
[strallc:2695959] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5f2ae29d90]
[strallc:2695959] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5f2ae29e40]
[strallc:2695959] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElementUnitTests(_start+0x25)[0x559c1fdbaf95]
[strallc:2695959] *** End of error message ***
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
"runElementUnitTests" end time: Dec 08 04:16 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.91e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.00071 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.00017 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.64e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.66e-05 sec)

Total Time: 0.00113 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 08 04:16 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runTensorNormUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.15e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000342 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000122 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (9.95e-05 sec)

Total Time: 0.0007 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 08 04:16 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.19e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.38e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.42e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.49e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.33e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.02e-05 sec)

Total Time: 0.000137 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 08 04:16 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runThermostaticUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000178 sec)
[strallc:2695987] *** Process received signal ***
[strallc:2695987] Signal: Floating point exception (8)
[strallc:2695987] Signal code: Invalid floating point operation (7)
[strallc:2695987] Failing at address: 0x7f0f3b748120
[strallc:2695987] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0f40a42520]
[strallc:2695987] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0f3b748120]
[strallc:2695987] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0f3b6c8c1a]
[strallc:2695987] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0f3b7683e3]
[strallc:2695987] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0f3b464a13]
[strallc:2695987] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0f3b520ce5]
[strallc:2695987] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0f3baf02c3]
[strallc:2695987] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0f3baf97f9]
[strallc:2695987] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0f3ba9a628]
[strallc:2695987] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0f3ba9dc2d]
[strallc:2695987] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0f3ba9dea9]
[strallc:2695987] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0f41596d23]
[strallc:2695987] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0f4a5cb48f]
[strallc:2695987] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0f4a5dad75]
[strallc:2695987] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0f4a6abda5]
[strallc:2695987] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0f4a6ac285]
[strallc:2695987] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fc2787ec68]
[strallc:2695987] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0f4a6781cb]
[strallc:2695987] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0f4a67e183]
[strallc:2695987] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0f4a680093]
[strallc:2695987] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0f4a680c57]
[strallc:2695987] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55fc2786e22f]
[strallc:2695987] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0f40a29d90]
[strallc:2695987] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0f40a29e40]
[strallc:2695987] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55fc2786e325]
[strallc:2695987] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 08 04:16 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runElastostaticUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7.82e-06)

Running unit tests ...

[strallc:2695994] *** Process received signal ***
[strallc:2695994] Signal: Floating point exception (8)
[strallc:2695994] Signal code: Invalid floating point operation (7)
[strallc:2695994] Failing at address: 0x7f2dc4748120
[strallc:2695994] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2dc9a42520]
[strallc:2695994] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2dc4748120]
[strallc:2695994] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2dc46c8c1a]
[strallc:2695994] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2dc47683e3]
[strallc:2695994] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2dc4464a13]
[strallc:2695994] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2dc4520ce5]
[strallc:2695994] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2dc4af02c3]
[strallc:2695994] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2dc4af97f9]
[strallc:2695994] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2dc4a9a628]
[strallc:2695994] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2dc4a9dc2d]
[strallc:2695994] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2dc4a9dea9]
[strallc:2695994] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2dca0afd23]
[strallc:2695994] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2dcab7848f]
[strallc:2695994] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2dcab87d75]
[strallc:2695994] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2dd3521da5]
[strallc:2695994] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2dd3522285]
[strallc:2695994] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x564ffb209323]
[strallc:2695994] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2dcabe01cb]
[strallc:2695994] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2dcabe6183]
[strallc:2695994] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2dcabe8093]
[strallc:2695994] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2dcabe8c57]
[strallc:2695994] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticUnitTests(main+0x4f)[0x564ffb1f911f]
[strallc:2695994] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2dc9a29d90]
[strallc:2695994] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2dc9a29e40]
[strallc:2695994] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticUnitTests(_start+0x25)[0x564ffb1f9215]
[strallc:2695994] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 08 04:16 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.89e-06)

Running unit tests ...

[strallc:2696001] *** Process received signal ***
[strallc:2696001] Signal: Floating point exception (8)
[strallc:2696001] Signal code: Invalid floating point operation (7)
[strallc:2696001] Failing at address: 0x7fb83fb48120
[strallc:2696001] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb844e42520]
[strallc:2696001] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb83fb48120]
[strallc:2696001] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb83fac8c1a]
[strallc:2696001] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb83fb683e3]
[strallc:2696001] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb83f864a13]
[strallc:2696001] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb83f920ce5]
[strallc:2696001] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb83fef02c3]
[strallc:2696001] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb83fef97f9]
[strallc:2696001] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb83fe9a628]
[strallc:2696001] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb83fe9dc2d]
[strallc:2696001] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb83fe9dea9]
[strallc:2696001] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb845973d23]
[strallc:2696001] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb8459e848f]
[strallc:2696001] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb8459f7d75]
[strallc:2696001] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb84ea27da5]
[strallc:2696001] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb84ea28285]
[strallc:2696001] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55ec25452273]
[strallc:2696001] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb84e9f41cb]
[strallc:2696001] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb84e9fa183]
[strallc:2696001] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb84e9fc093]
[strallc:2696001] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb84e9fcc57]
[strallc:2696001] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55ec2543d95f]
[strallc:2696001] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb844e29d90]
[strallc:2696001] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb844e29e40]
[strallc:2696001] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55ec2543da55]
[strallc:2696001] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 08 04:16 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runThermoelasticUnitTests" start time: Dec 08 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.34e-06)

Running unit tests ...

[strallc:2696009] *** Process received signal ***
[strallc:2696009] Signal: Floating point exception (8)
[strallc:2696009] Signal code: Invalid floating point operation (7)
[strallc:2696009] Failing at address: 0x7f602e748120
[strallc:2696009] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6033a42520]
[strallc:2696009] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f602e748120]
[strallc:2696009] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f602e6c8c1a]
[strallc:2696009] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f602e7683e3]
[strallc:2696009] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f602e464a13]
[strallc:2696009] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f602e520ce5]
[strallc:2696009] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f602eaf02c3]
[strallc:2696009] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f602eaf97f9]
[strallc:2696009] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f602ea9a628]
[strallc:2696009] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f602ea9dc2d]
[strallc:2696009] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f602ea9dea9]
[strallc:2696009] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6034196d23]
[strallc:2696009] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6034b6a48f]
[strallc:2696009] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6034b79d75]
[strallc:2696009] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f603d5b8540]
[strallc:2696009] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55a35ed00c89]
[strallc:2696009] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6034cb91cb]
[strallc:2696009] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6034cbf183]
[strallc:2696009] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6034cc1093]
[strallc:2696009] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6034cc1c57]
[strallc:2696009] [20] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x55a35ecfd90f]
[strallc:2696009] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6033a29d90]
[strallc:2696009] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6033a29e40]
[strallc:2696009] [23] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x55a35ecfda05]
[strallc:2696009] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 08 04:17 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runAugLagStressUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.81e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (6.72e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (3.18e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (4.16e-05 sec)
[strallc:2696016] *** Process received signal ***
[strallc:2696016] Signal: Floating point exception (8)
[strallc:2696016] Signal code: Invalid floating point operation (7)
[strallc:2696016] Failing at address: 0x7f8b7f748120
[strallc:2696016] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8b85042520]
[strallc:2696016] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8b7f748120]
[strallc:2696016] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8b7f6c8c1a]
[strallc:2696016] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8b7f7683e3]
[strallc:2696016] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8b7f464a13]
[strallc:2696016] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8b7f520ce5]
[strallc:2696016] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8b7faf02c3]
[strallc:2696016] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8b7faf97f9]
[strallc:2696016] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8b7fa9a628]
[strallc:2696016] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8b7fa9dc2d]
[strallc:2696016] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8b7fa9dea9]
[strallc:2696016] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8b85b96d23]
[strallc:2696016] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8b8688248f]
[strallc:2696016] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8b86891d75]
[strallc:2696016] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8b8f2bbda5]
[strallc:2696016] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8b8f2bc285]
[strallc:2696016] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x558a12913138]
[strallc:2696016] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8b8f2881cb]
[strallc:2696016] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8b8f28e183]
[strallc:2696016] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8b8f290093]
[strallc:2696016] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8b8f290c57]
[strallc:2696016] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressUnitTests(main+0x4f)[0x558a1290979f]
[strallc:2696016] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8b85029d90]
[strallc:2696016] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8b85029e40]
[strallc:2696016] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressUnitTests(_start+0x25)[0x558a12909895]
[strallc:2696016] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 08 04:17 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runElectrostaticsUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.87e-06)

Running unit tests ...

[strallc:2696026] *** Process received signal ***
[strallc:2696026] Signal: Floating point exception (8)
[strallc:2696026] Signal code: Invalid floating point operation (7)
[strallc:2696026] Failing at address: 0x7f48bef48120
[strallc:2696026] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f48c4242520]
[strallc:2696026] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f48bef48120]
[strallc:2696026] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f48beec8c1a]
[strallc:2696026] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f48bef683e3]
[strallc:2696026] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f48bec64a13]
[strallc:2696026] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f48bed20ce5]
[strallc:2696026] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f48bf2f02c3]
[strallc:2696026] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f48bf2f97f9]
[strallc:2696026] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f48bf29a628]
[strallc:2696026] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f48bf29dc2d]
[strallc:2696026] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f48bf29dea9]
[strallc:2696026] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f48c4996d23]
[strallc:2696026] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f48c532048f]
[strallc:2696026] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f48c532fd75]
[strallc:2696026] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f48cdd72da5]
[strallc:2696026] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f48cdd73285]
[strallc:2696026] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56212966f748]
[strallc:2696026] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f48cdc181cb]
[strallc:2696026] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f48cdc1e183]
[strallc:2696026] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f48cdc20093]
[strallc:2696026] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f48cdc20c57]
[strallc:2696026] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x56212966a90f]
[strallc:2696026] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f48c4229d90]
[strallc:2696026] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f48c4229e40]
[strallc:2696026] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x56212966aa05]
[strallc:2696026] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 08 04:17 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runElectroelasticUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.61e-06)

Running unit tests ...

[strallc:2696034] *** Process received signal ***
[strallc:2696034] Signal: Floating point exception (8)
[strallc:2696034] Signal code: Invalid floating point operation (7)
[strallc:2696034] Failing at address: 0x7f6b66148120
[strallc:2696034] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6b6b442520]
[strallc:2696034] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6b66148120]
[strallc:2696034] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6b660c8c1a]
[strallc:2696034] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6b661683e3]
[strallc:2696034] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6b65e64a13]
[strallc:2696034] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6b65f20ce5]
[strallc:2696034] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6b664f02c3]
[strallc:2696034] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6b664f97f9]
[strallc:2696034] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6b6649a628]
[strallc:2696034] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6b6649dc2d]
[strallc:2696034] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6b6649dea9]
[strallc:2696034] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6b6bf96d23]
[strallc:2696034] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6b6c53248f]
[strallc:2696034] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6b6c541d75]
[strallc:2696034] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6b7505eda5]
[strallc:2696034] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6b7505f285]
[strallc:2696034] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55873fc93ed3]
[strallc:2696034] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6b7502b1cb]
[strallc:2696034] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6b75031183]
[strallc:2696034] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6b75033093]
[strallc:2696034] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6b75033c57]
[strallc:2696034] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55873fc91f5f]
[strallc:2696034] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6b6b429d90]
[strallc:2696034] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6b6b429e40]
[strallc:2696034] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55873fc92055]
[strallc:2696034] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 08 04:17 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.79e-06)

Running unit tests ...

[strallc:2696041] *** Process received signal ***
[strallc:2696041] Signal: Floating point exception (8)
[strallc:2696041] Signal code: Invalid floating point operation (7)
[strallc:2696041] Failing at address: 0x7fc070348120
[strallc:2696041] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc075642520]
[strallc:2696041] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc070348120]
[strallc:2696041] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc0702c8c1a]
[strallc:2696041] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc0703683e3]
[strallc:2696041] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc070064a13]
[strallc:2696041] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc070120ce5]
[strallc:2696041] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc0706f02c3]
[strallc:2696041] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc0706f97f9]
[strallc:2696041] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc07069a628]
[strallc:2696041] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc07069dc2d]
[strallc:2696041] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc07069dea9]
[strallc:2696041] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc076196d23]
[strallc:2696041] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc07f1cb48f]
[strallc:2696041] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc07f1dad75]
[strallc:2696041] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fc07f2a9540]
[strallc:2696041] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5603ae843562]
[strallc:2696041] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc07f2781cb]
[strallc:2696041] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc07f27e183]
[strallc:2696041] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc07f280093]
[strallc:2696041] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc07f280c57]
[strallc:2696041] [20] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5603ae84184f]
[strallc:2696041] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc075629d90]
[strallc:2696041] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc075629e40]
[strallc:2696041] [23] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5603ae841945]
[strallc:2696041] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 08 04:17 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.75e-06)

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
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000036 s
             total time spent:                                  0.000041 s

TachoSolver: Release
====================
[Passed] (0.000626 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000182 sec)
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
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.000172 sec)
[strallc:2696048] *** Process received signal ***
[strallc:2696048] Signal: Floating point exception (8)
[strallc:2696048] Signal code: Invalid floating point operation (7)
[strallc:2696048] Failing at address: 0x7f72eab48120
[strallc:2696048] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f72f0042520]
[strallc:2696048] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f72eab48120]
[strallc:2696048] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f72eaac8c1a]
[strallc:2696048] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f72eab683e3]
[strallc:2696048] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f72ea864a13]
[strallc:2696048] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f72ea920ce5]
[strallc:2696048] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f72eaef02c3]
[strallc:2696048] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f72eaef97f9]
[strallc:2696048] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f72eae9a628]
[strallc:2696048] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f72eae9dc2d]
[strallc:2696048] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f72eae9dea9]
[strallc:2696048] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f72f1134d23]
[strallc:2696048] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f72f11a948f]
[strallc:2696048] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f72f11b8d75]
[strallc:2696048] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f72fa86bda5]
[strallc:2696048] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f72fa86c285]
[strallc:2696048] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5626fcc54b56]
[strallc:2696048] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f72f12b91cb]
[strallc:2696048] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f72f12bf183]
[strallc:2696048] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f72f12c1093]
[strallc:2696048] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f72f12c1c57]
[strallc:2696048] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5626fcc46fff]
[strallc:2696048] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f72f0029d90]
[strallc:2696048] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f72f0029e40]
[strallc:2696048] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5626fcc470f5]
[strallc:2696048] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 08 04:17 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000533 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000127 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000233 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000115 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (6.47e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (5.86e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (6.81e-05 sec)
[strallc:2696055] *** Process received signal ***
[strallc:2696055] Signal: Floating point exception (8)
[strallc:2696055] Signal code: Invalid floating point operation (7)
[strallc:2696055] Failing at address: 0x7ff5d9b48120
[strallc:2696055] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff5df442520]
[strallc:2696055] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff5d9b48120]
[strallc:2696055] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff5d9ac8c1a]
[strallc:2696055] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff5d9b683e3]
[strallc:2696055] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff5d9864a13]
[strallc:2696055] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff5d9920ce5]
[strallc:2696055] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff5d9ef02c3]
[strallc:2696055] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff5d9ef97f9]
[strallc:2696055] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff5d9e9a628]
[strallc:2696055] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff5d9e9dc2d]
[strallc:2696055] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff5d9e9dea9]
[strallc:2696055] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff5dff96d23]
[strallc:2696055] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff5e050148f]
[strallc:2696055] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff5e0510d75]
[strallc:2696055] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff5e9646da5]
[strallc:2696055] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff5e9647285]
[strallc:2696055] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d2c0c90ca8]
[strallc:2696055] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff5e96131cb]
[strallc:2696055] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff5e9619183]
[strallc:2696055] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff5e961b093]
[strallc:2696055] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff5e961bc57]
[strallc:2696055] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55d2c0c87e1f]
[strallc:2696055] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff5df429d90]
[strallc:2696055] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff5df429e40]
[strallc:2696055] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55d2c0c87f15]
[strallc:2696055] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 08 04:17 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

[strallc:2696062] *** Process received signal ***
[strallc:2696062] Signal: Floating point exception (8)
[strallc:2696062] Signal code: Invalid floating point operation (7)
[strallc:2696062] Failing at address: 0x7efdbe948120
[strallc:2696062] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7efdc4242520]
[strallc:2696062] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7efdbe948120]
[strallc:2696062] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7efdbe8c8c1a]
[strallc:2696062] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7efdbe9683e3]
[strallc:2696062] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7efdbe664a13]
[strallc:2696062] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7efdbe720ce5]
[strallc:2696062] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7efdbecf02c3]
[strallc:2696062] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7efdbecf97f9]
[strallc:2696062] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7efdbec9a628]
[strallc:2696062] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7efdbec9dc2d]
[strallc:2696062] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7efdbec9dea9]
[strallc:2696062] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7efdc4996d23]
[strallc:2696062] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7efdc5a5148f]
[strallc:2696062] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7efdc5a60d75]
[strallc:2696062] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7efdce479da5]
[strallc:2696062] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7efdce47a285]
[strallc:2696062] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55b4a09b880f]
[strallc:2696062] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7efdc5ab91cb]
[strallc:2696062] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7efdc5abf183]
[strallc:2696062] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7efdc5ac1093]
[strallc:2696062] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7efdc5ac1c57]
[strallc:2696062] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b4a09b4d5f]
[strallc:2696062] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7efdc4229d90]
[strallc:2696062] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7efdc4229e40]
[strallc:2696062] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b4a09b4e55]
[strallc:2696062] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 08 04:17 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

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
             time for copying A into supernodes:                0.000041 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000089 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00825 sec)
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
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000011 s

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
[Passed] (0.00566 sec)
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
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000054 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000034 s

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000047 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.713597e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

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
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000008 s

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
[Passed] (0.0193 sec)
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
[Passed] (0.00393 sec)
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
[Passed] (0.00391 sec)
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
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000050 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.549468e-12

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.503563e-12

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
             total time spent:                                  0.000031 s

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
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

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
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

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
             total time spent:                                  0.000031 s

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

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
             total time spent:                                  0.000031 s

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

Total Time: 0.0607 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 08 04:17 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.75e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.09e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.95e-05 sec)
[strallc:2696076] *** Process received signal ***
[strallc:2696076] Signal: Floating point exception (8)
[strallc:2696076] Signal code: Invalid floating point operation (7)
[strallc:2696076] Failing at address: 0x7f106af48120
[strallc:2696076] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1070242520]
[strallc:2696076] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f106af48120]
[strallc:2696076] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f106aec8c1a]
[strallc:2696076] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f106af683e3]
[strallc:2696076] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f106ac64a13]
[strallc:2696076] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f106ad20ce5]
[strallc:2696076] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f106b2f02c3]
[strallc:2696076] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f106b2f97f9]
[strallc:2696076] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f106b29a628]
[strallc:2696076] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f106b29dc2d]
[strallc:2696076] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f106b29dea9]
[strallc:2696076] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1070d73d23]
[strallc:2696076] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1070de848f]
[strallc:2696076] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1070df7d75]
[strallc:2696076] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1079e24da5]
[strallc:2696076] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1079e25285]
[strallc:2696076] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x560f52ade5cb]
[strallc:2696076] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1079df11cb]
[strallc:2696076] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1079df7183]
[strallc:2696076] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1079df9093]
[strallc:2696076] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1079df9c57]
[strallc:2696076] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x560f52ace29f]
[strallc:2696076] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1070229d90]
[strallc:2696076] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1070229e40]
[strallc:2696076] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x560f52ace395]
[strallc:2696076] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 08 04:17 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.47e-06)

Running unit tests ...

[strallc:2696083] *** Process received signal ***
[strallc:2696083] Signal: Floating point exception (8)
[strallc:2696083] Signal code: Invalid floating point operation (7)
[strallc:2696083] Failing at address: 0x7f9b57d48120
[strallc:2696083] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9b5d042520]
[strallc:2696083] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9b57d48120]
[strallc:2696083] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9b57cc8c1a]
[strallc:2696083] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9b57d683e3]
[strallc:2696083] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9b57a64a13]
[strallc:2696083] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9b57b20ce5]
[strallc:2696083] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9b580f02c3]
[strallc:2696083] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9b580f97f9]
[strallc:2696083] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9b5809a628]
[strallc:2696083] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9b5809dc2d]
[strallc:2696083] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9b5809dea9]
[strallc:2696083] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9b5d6afd23]
[strallc:2696083] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9b5e15848f]
[strallc:2696083] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9b5e167d75]
[strallc:2696083] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9b66afada5]
[strallc:2696083] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9b66afb285]
[strallc:2696083] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5559f27f8828]
[strallc:2696083] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9b5e1e01cb]
[strallc:2696083] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9b5e1e6183]
[strallc:2696083] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9b5e1e8093]
[strallc:2696083] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9b5e1e8c57]
[strallc:2696083] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x5559f27dab2f]
[strallc:2696083] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9b5d029d90]
[strallc:2696083] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9b5d029e40]
[strallc:2696083] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x5559f27dac25]
[strallc:2696083] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 08 04:17 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.01e-06)

Running unit tests ...

[strallc:2696090] *** Process received signal ***
[strallc:2696090] Signal: Floating point exception (8)
[strallc:2696090] Signal code: Invalid floating point operation (7)
[strallc:2696090] Failing at address: 0x7f865c148120
[strallc:2696090] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8661a42520]
[strallc:2696090] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f865c148120]
[strallc:2696090] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f865c0c8c1a]
[strallc:2696090] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f865c1683e3]
[strallc:2696090] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f865be64a13]
[strallc:2696090] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f865bf20ce5]
[strallc:2696090] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f865c4f02c3]
[strallc:2696090] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f865c4f97f9]
[strallc:2696090] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f865c49a628]
[strallc:2696090] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f865c49dc2d]
[strallc:2696090] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f865c49dea9]
[strallc:2696090] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8662596d23]
[strallc:2696090] [12] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f866328248f]
[strallc:2696090] [13] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8663291d75]
[strallc:2696090] [14] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f866bcc1da5]
[strallc:2696090] [15] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f866bcc2285]
[strallc:2696090] [16] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55843b08c033]
[strallc:2696090] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f866bc8e1cb]
[strallc:2696090] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f866bc94183]
[strallc:2696090] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f866bc96093]
[strallc:2696090] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f866bc96c57]
[strallc:2696090] [21] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55843b083bef]
[strallc:2696090] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8661a29d90]
[strallc:2696090] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8661a29e40]
[strallc:2696090] [24] /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55843b083ce5]
[strallc:2696090] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 08 04:17 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runTachoSolverUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.98e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 5.3327e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.6106e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000089 s
             total time spent:                                  0.000127 s

ExternalInterface:: factorize time 0.000164677
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000073 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.00046128
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000005 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
             total time spent:                                  0.000002 s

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000372624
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

ExternalInterface:: analyze time 2.6162e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 5.382e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000074 s
             total time spent:                                  0.000076 s

ExternalInterface:: factorize time 0.000110736
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000003 s

tacho:: solve time (10) = 0.00037064
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000015 s
             total time spent:                                  0.000017 s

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

tacho:: solve time (10) = 0.000318742
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00229 sec)

Total Time: 0.00245 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 08 04:17 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests
"runMeshMapUnitTests" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.37e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0138 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00659 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00113 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00538 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.24e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (5.09e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00358 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00347 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00336 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00122 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00376 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00353 sec)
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
 [FAILED]  (0.0013 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00358 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.212 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.16 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.45 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[23171,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.71 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 08 04:17 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-wsno46k/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 08 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.4e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (8e-06 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (9e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (3e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (1e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (7e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (9e-06 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (9.6e-05 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.4e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (3e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (2.9e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.3e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (3.5e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.7e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.4e-05 sec)

Total Time: 0.000511 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 08 04:17 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 08 04:17 MST
