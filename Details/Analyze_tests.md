Start testing: Dec 18 04:16 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.28e-06)

Running unit tests ...

[strallc:3242445] *** Process received signal ***
[strallc:3242445] Signal: Floating point exception (8)
[strallc:3242445] Signal code: Invalid floating point operation (7)
[strallc:3242445] Failing at address: 0x7f5125b48120
[strallc:3242445] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f512ae42520]
[strallc:3242445] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5125b48120]
[strallc:3242445] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5125ac8c1a]
[strallc:3242445] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5125b683e3]
[strallc:3242445] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5125864a13]
[strallc:3242445] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5125920ce5]
[strallc:3242445] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5125ef02c3]
[strallc:3242445] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5125ef97f9]
[strallc:3242445] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5125e9a628]
[strallc:3242445] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5125e9dc2d]
[strallc:3242445] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5125e9dea9]
[strallc:3242445] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f512bf22d23]
[strallc:3242445] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f512bfa948f]
[strallc:3242445] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f512bfb8d75]
[strallc:3242445] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f51349e3da5]
[strallc:3242445] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f51349e4285]
[strallc:3242445] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x56388c4b0796]
[strallc:3242445] [17] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x56388c4b21ad]
[strallc:3242445] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f512c0b91cb]
[strallc:3242445] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f512c0bf183]
[strallc:3242445] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f512c0c1093]
[strallc:3242445] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f512c0c1c57]
[strallc:3242445] [22] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x56388c488b7f]
[strallc:3242445] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f512ae29d90]
[strallc:3242445] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f512ae29e40]
[strallc:3242445] [25] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x56388c488c75]
[strallc:3242445] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 18 04:16 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runBLASUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (8.14e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (3.11e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.9e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (6.91e-06 sec)
[strallc:3242452] *** Process received signal ***
[strallc:3242452] Signal: Floating point exception (8)
[strallc:3242452] Signal code: Invalid floating point operation (7)
[strallc:3242452] Failing at address: 0x7f9578d48120
[strallc:3242452] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9587c42520]
[strallc:3242452] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9578d48120]
[strallc:3242452] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9578cc8c1a]
[strallc:3242452] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9578d683e3]
[strallc:3242452] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9578a64a13]
[strallc:3242452] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9578b20ce5]
[strallc:3242452] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f95790f02c3]
[strallc:3242452] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f95790f97f9]
[strallc:3242452] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f957909a628]
[strallc:3242452] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f957909dc2d]
[strallc:3242452] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f957909dea9]
[strallc:3242452] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9587e92d23]
[strallc:3242452] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9588e4648f]
[strallc:3242452] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9588e55d75]
[strallc:3242452] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9588fceda5]
[strallc:3242452] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9588fcf285]
[strallc:3242452] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5602ac373ca8]
[strallc:3242452] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9588f9b1cb]
[strallc:3242452] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9588fa1183]
[strallc:3242452] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9588fa3093]
[strallc:3242452] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9588fa3c57]
[strallc:3242452] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BLASUnitTests(main+0x4f)[0x5602ac3719af]
[strallc:3242452] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9587c29d90]
[strallc:3242452] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9587c29e40]
[strallc:3242452] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BLASUnitTests(_start+0x25)[0x5602ac371aa5]
[strallc:3242452] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 18 04:16 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runElectroThermalUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.27e-06)

Running unit tests ...

[strallc:3242459] *** Process received signal ***
[strallc:3242459] Signal: Floating point exception (8)
[strallc:3242459] Signal code: Invalid floating point operation (7)
[strallc:3242459] Failing at address: 0x7f2ac7948120
[strallc:3242459] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2accc42520]
[strallc:3242459] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2ac7948120]
[strallc:3242459] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2ac78c8c1a]
[strallc:3242459] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2ac79683e3]
[strallc:3242459] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2ac7664a13]
[strallc:3242459] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2ac7720ce5]
[strallc:3242459] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2ac7cf02c3]
[strallc:3242459] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2ac7cf97f9]
[strallc:3242459] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2ac7c9a628]
[strallc:3242459] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2ac7c9dc2d]
[strallc:3242459] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2ac7c9dea9]
[strallc:3242459] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2acdd14d23]
[strallc:3242459] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2ad659648f]
[strallc:3242459] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2ad65a5d75]
[strallc:3242459] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2ad672dda5]
[strallc:3242459] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2ad672e285]
[strallc:3242459] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x5639684cc712]
[strallc:3242459] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2acdde01cb]
[strallc:3242459] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2acdde6183]
[strallc:3242459] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2acdde8093]
[strallc:3242459] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2acdde8c57]
[strallc:3242459] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5639684ca44f]
[strallc:3242459] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2accc29d90]
[strallc:3242459] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2accc29e40]
[strallc:3242459] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5639684ca545]
[strallc:3242459] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 18 04:16 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.72e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000316 sec)
[strallc:3242466] *** Process received signal ***
[strallc:3242466] Signal: Floating point exception (8)
[strallc:3242466] Signal code: Invalid floating point operation (7)
[strallc:3242466] Failing at address: 0x7f0a3e148120
[strallc:3242466] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0a43442520]
[strallc:3242466] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0a3e148120]
[strallc:3242466] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0a3e0c8c1a]
[strallc:3242466] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0a3e1683e3]
[strallc:3242466] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0a3de64a13]
[strallc:3242466] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0a3df20ce5]
[strallc:3242466] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0a3e4f02c3]
[strallc:3242466] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0a3e4f97f9]
[strallc:3242466] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0a3e49a628]
[strallc:3242466] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0a3e49dc2d]
[strallc:3242466] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0a3e49dea9]
[strallc:3242466] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0a43f96d23]
[strallc:3242466] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0a4cfad48f]
[strallc:3242466] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0a4cfbcd75]
[strallc:3242466] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0a4d08dda5]
[strallc:3242466] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0a4d08e285]
[strallc:3242466] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x559f7c81fd6e]
[strallc:3242466] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0a4d05a1cb]
[strallc:3242466] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0a4d060183]
[strallc:3242466] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0a4d062093]
[strallc:3242466] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0a4d062c57]
[strallc:3242466] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x559f7c81b8df]
[strallc:3242466] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0a43429d90]
[strallc:3242466] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0a43429e40]
[strallc:3242466] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x559f7c81b9d5]
[strallc:3242466] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 18 04:16 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.21e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000141 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (9.97e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.29e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.84e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.05e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.82e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.81e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.93e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.9e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.79e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.15e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.00016 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (7.17e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.67e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (6.3e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.62e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.56e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (6.09e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.7e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (6.08e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (6e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.93e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5.87e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (5.83e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (5.85e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (5.84e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (5.81e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (5.87e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (5.8e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (5.83e-05 sec)

Total Time: 0.0021 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 18 04:16 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.78e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.00021 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.74e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.00016 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00125 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000131 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00122 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000116 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000301 sec)

Total Time: 0.00355 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 18 04:16 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runMaterialBasisUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.94e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000509 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000189 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000145 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.00016 sec)

Total Time: 0.00117 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 18 04:16 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runReadDataUnitTests" start time: Dec 18 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.69e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.46e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.08e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.3e-05 sec)
[strallc:3242495] *** Process received signal ***
[strallc:3242495] Signal: Floating point exception (8)
[strallc:3242495] Signal code: Invalid floating point operation (7)
[strallc:3242495] Failing at address: 0x7fb52a348120
[strallc:3242495] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb52f642520]
[strallc:3242495] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb52a348120]
[strallc:3242495] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb52a2c8c1a]
[strallc:3242495] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb52a3683e3]
[strallc:3242495] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb52a064a13]
[strallc:3242495] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb52a120ce5]
[strallc:3242495] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb52a6f02c3]
[strallc:3242495] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb52a6f97f9]
[strallc:3242495] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb52a69a628]
[strallc:3242495] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb52a69dc2d]
[strallc:3242495] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb52a69dea9]
[strallc:3242495] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb52fd96d23]
[strallc:3242495] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb538fc348f]
[strallc:3242495] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb538fd2d75]
[strallc:3242495] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb5390a3da5]
[strallc:3242495] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb5390a4285]
[strallc:3242495] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5594094b2927]
[strallc:3242495] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb5390701cb]
[strallc:3242495] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb539076183]
[strallc:3242495] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb539078093]
[strallc:3242495] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb539078c57]
[strallc:3242495] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ReadDataUnitTests(main+0x4f)[0x5594094ae57f]
[strallc:3242495] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb52f629d90]
[strallc:3242495] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb52f629e40]
[strallc:3242495] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ReadDataUnitTests(_start+0x25)[0x5594094ae675]
[strallc:3242495] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 18 04:17 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.09e-06)

Running unit tests ...

[strallc:3242505] *** Process received signal ***
[strallc:3242505] Signal: Floating point exception (8)
[strallc:3242505] Signal code: Invalid floating point operation (7)
[strallc:3242505] Failing at address: 0x7f7832748120
[strallc:3242505] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7837a42520]
[strallc:3242505] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7832748120]
[strallc:3242505] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78326c8c1a]
[strallc:3242505] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78327683e3]
[strallc:3242505] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7832464a13]
[strallc:3242505] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7832520ce5]
[strallc:3242505] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7832af02c3]
[strallc:3242505] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7832af97f9]
[strallc:3242505] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7832a9a628]
[strallc:3242505] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7832a9dc2d]
[strallc:3242505] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7832a9dea9]
[strallc:3242505] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7838596d23]
[strallc:3242505] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7838b1248f]
[strallc:3242505] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7838b21d75]
[strallc:3242505] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7841640da5]
[strallc:3242505] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7841641285]
[strallc:3242505] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x556e88c36b82]
[strallc:3242505] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f784160d1cb]
[strallc:3242505] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7841613183]
[strallc:3242505] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7841615093]
[strallc:3242505] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7841615c57]
[strallc:3242505] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x556e88c343df]
[strallc:3242505] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7837a29d90]
[strallc:3242505] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7837a29e40]
[strallc:3242505] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x556e88c344d5]
[strallc:3242505] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 18 04:17 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runElementUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.24e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (6.48e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.99e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.53e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.03e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.25e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.43e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.55e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9.92e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.08e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.4e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.54e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.04e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (4.9e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000181 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000177 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.43e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.03e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.9e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.85e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.76e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000129 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.35e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.17e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.53e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.34e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.56e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (2.95e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.6e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (3.22e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.15e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.62e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.08e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.27e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.91e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.17e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.31e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.06e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (2.9e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.35e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.85e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.83e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.25e-05 sec)
[strallc:3242512] *** Process received signal ***
[strallc:3242512] Signal: Floating point exception (8)
[strallc:3242512] Signal code: Invalid floating point operation (7)
[strallc:3242512] Failing at address: 0x7f850dd48120
[strallc:3242512] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f851c242520]
[strallc:3242512] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f850dd48120]
[strallc:3242512] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f850dcc8c1a]
[strallc:3242512] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f850dd683e3]
[strallc:3242512] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f850da64a13]
[strallc:3242512] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f850db20ce5]
[strallc:3242512] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f850e0f02c3]
[strallc:3242512] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f850e0f97f9]
[strallc:3242512] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f850e09a628]
[strallc:3242512] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f850e09dc2d]
[strallc:3242512] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f850e09dea9]
[strallc:3242512] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f851c470d23]
[strallc:3242512] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f851c8e148f]
[strallc:3242512] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f851c8f0d75]
[strallc:3242512] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f851cf99da5]
[strallc:3242512] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f851cf9a285]
[strallc:3242512] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5653312689a8]
[strallc:3242512] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f851ce3f1cb]
[strallc:3242512] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f851ce45183]
[strallc:3242512] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f851ce47093]
[strallc:3242512] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f851ce47c57]
[strallc:3242512] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElementUnitTests(main+0x4f)[0x56533123ee9f]
[strallc:3242512] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f851c229d90]
[strallc:3242512] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f851c229e40]
[strallc:3242512] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElementUnitTests(_start+0x25)[0x56533123ef95]
[strallc:3242512] *** End of error message ***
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
"runElementUnitTests" end time: Dec 18 04:17 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.86e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000217 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.04e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.94e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (5.06e-06 sec)

Total Time: 0.00036 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.15 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 18 04:17 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runTensorNormUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000408 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000138 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000106 sec)

Total Time: 0.00081 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 18 04:17 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.58e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (4.94e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.55e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.07e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.03e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (7.01e-06 sec)

Total Time: 0.000112 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 18 04:17 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runThermostaticUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000176 sec)
[strallc:3242540] *** Process received signal ***
[strallc:3242540] Signal: Floating point exception (8)
[strallc:3242540] Signal code: Invalid floating point operation (7)
[strallc:3242540] Failing at address: 0x7faabcd48120
[strallc:3242540] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7faac2042520]
[strallc:3242540] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7faabcd48120]
[strallc:3242540] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7faabccc8c1a]
[strallc:3242540] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7faabcd683e3]
[strallc:3242540] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7faabca64a13]
[strallc:3242540] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7faabcb20ce5]
[strallc:3242540] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7faabd0f02c3]
[strallc:3242540] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7faabd0f97f9]
[strallc:3242540] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7faabd09a628]
[strallc:3242540] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7faabd09dc2d]
[strallc:3242540] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7faabd09dea9]
[strallc:3242540] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7faac2796d23]
[strallc:3242540] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7faac316a48f]
[strallc:3242540] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7faac3179d75]
[strallc:3242540] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7faacbbbbda5]
[strallc:3242540] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faacbbbc285]
[strallc:3242540] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56043a41cc68]
[strallc:3242540] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7faac32b91cb]
[strallc:3242540] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7faac32bf183]
[strallc:3242540] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7faac32c1093]
[strallc:3242540] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7faac32c1c57]
[strallc:3242540] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermostaticUnitTests(main+0x4f)[0x56043a40c22f]
[strallc:3242540] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7faac2029d90]
[strallc:3242540] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7faac2029e40]
[strallc:3242540] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermostaticUnitTests(_start+0x25)[0x56043a40c325]
[strallc:3242540] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 18 04:17 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runElastostaticUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.1e-06)

Running unit tests ...

[strallc:3242547] *** Process received signal ***
[strallc:3242547] Signal: Floating point exception (8)
[strallc:3242547] Signal code: Invalid floating point operation (7)
[strallc:3242547] Failing at address: 0x7fcc66148120
[strallc:3242547] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcc6b442520]
[strallc:3242547] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcc66148120]
[strallc:3242547] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcc660c8c1a]
[strallc:3242547] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcc661683e3]
[strallc:3242547] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcc65e64a13]
[strallc:3242547] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcc65f20ce5]
[strallc:3242547] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcc664f02c3]
[strallc:3242547] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcc664f97f9]
[strallc:3242547] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcc6649a628]
[strallc:3242547] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcc6649dc2d]
[strallc:3242547] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcc6649dea9]
[strallc:3242547] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcc6baafd23]
[strallc:3242547] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcc6c57848f]
[strallc:3242547] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcc6c587d75]
[strallc:3242547] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcc74f18da5]
[strallc:3242547] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcc74f19285]
[strallc:3242547] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55a2e498e323]
[strallc:3242547] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcc6c5e01cb]
[strallc:3242547] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcc6c5e6183]
[strallc:3242547] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcc6c5e8093]
[strallc:3242547] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcc6c5e8c57]
[strallc:3242547] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55a2e497e11f]
[strallc:3242547] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcc6b429d90]
[strallc:3242547] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcc6b429e40]
[strallc:3242547] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55a2e497e215]
[strallc:3242547] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 18 04:17 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

[strallc:3242554] *** Process received signal ***
[strallc:3242554] Signal: Floating point exception (8)
[strallc:3242554] Signal code: Invalid floating point operation (7)
[strallc:3242554] Failing at address: 0x7ff501f48120
[strallc:3242554] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff507242520]
[strallc:3242554] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff501f48120]
[strallc:3242554] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff501ec8c1a]
[strallc:3242554] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff501f683e3]
[strallc:3242554] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff501c64a13]
[strallc:3242554] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff501d20ce5]
[strallc:3242554] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff5022f02c3]
[strallc:3242554] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff5022f97f9]
[strallc:3242554] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff50229a628]
[strallc:3242554] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff50229dc2d]
[strallc:3242554] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff50229dea9]
[strallc:3242554] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff507d96d23]
[strallc:3242554] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff50832e48f]
[strallc:3242554] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff50833dd75]
[strallc:3242554] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff510e4fda5]
[strallc:3242554] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff510e50285]
[strallc:3242554] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5596760db273]
[strallc:3242554] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff510e1c1cb]
[strallc:3242554] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff510e22183]
[strallc:3242554] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff510e24093]
[strallc:3242554] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff510e24c57]
[strallc:3242554] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5596760c695f]
[strallc:3242554] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff507229d90]
[strallc:3242554] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff507229e40]
[strallc:3242554] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5596760c6a55]
[strallc:3242554] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 18 04:17 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runThermoelasticUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.67e-06)

Running unit tests ...

[strallc:3242561] *** Process received signal ***
[strallc:3242561] Signal: Floating point exception (8)
[strallc:3242561] Signal code: Invalid floating point operation (7)
[strallc:3242561] Failing at address: 0x7f1f6ad48120
[strallc:3242561] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1f70042520]
[strallc:3242561] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1f6ad48120]
[strallc:3242561] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1f6acc8c1a]
[strallc:3242561] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1f6ad683e3]
[strallc:3242561] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1f6aa64a13]
[strallc:3242561] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1f6ab20ce5]
[strallc:3242561] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1f6b0f02c3]
[strallc:3242561] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1f6b0f97f9]
[strallc:3242561] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1f6b09a628]
[strallc:3242561] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1f6b09dc2d]
[strallc:3242561] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1f6b09dea9]
[strallc:3242561] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1f706afd23]
[strallc:3242561] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1f7115248f]
[strallc:3242561] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1f71161d75]
[strallc:3242561] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f1f79ae1540]
[strallc:3242561] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x56255055cc89]
[strallc:3242561] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1f711e01cb]
[strallc:3242561] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1f711e6183]
[strallc:3242561] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1f711e8093]
[strallc:3242561] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1f711e8c57]
[strallc:3242561] [20] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x56255055990f]
[strallc:3242561] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1f70029d90]
[strallc:3242561] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1f70029e40]
[strallc:3242561] [23] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x562550559a05]
[strallc:3242561] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 18 04:17 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runAugLagStressUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.87e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.76e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.21e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.06e-05 sec)
[strallc:3242568] *** Process received signal ***
[strallc:3242568] Signal: Floating point exception (8)
[strallc:3242568] Signal code: Invalid floating point operation (7)
[strallc:3242568] Failing at address: 0x7f9e8e148120
[strallc:3242568] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9e93a42520]
[strallc:3242568] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9e8e148120]
[strallc:3242568] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9e8e0c8c1a]
[strallc:3242568] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9e8e1683e3]
[strallc:3242568] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9e8de64a13]
[strallc:3242568] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9e8df20ce5]
[strallc:3242568] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9e8e4f02c3]
[strallc:3242568] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9e8e4f97f9]
[strallc:3242568] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9e8e49a628]
[strallc:3242568] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9e8e49dc2d]
[strallc:3242568] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9e8e49dea9]
[strallc:3242568] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9e94596d23]
[strallc:3242568] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9e9527e48f]
[strallc:3242568] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9e9528dd75]
[strallc:3242568] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9e9dcb8da5]
[strallc:3242568] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9e9dcb9285]
[strallc:3242568] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557a12308138]
[strallc:3242568] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9e9dc851cb]
[strallc:3242568] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9e9dc8b183]
[strallc:3242568] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9e9dc8d093]
[strallc:3242568] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9e9dc8dc57]
[strallc:3242568] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressUnitTests(main+0x4f)[0x557a122fe79f]
[strallc:3242568] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9e93a29d90]
[strallc:3242568] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9e93a29e40]
[strallc:3242568] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressUnitTests(_start+0x25)[0x557a122fe895]
[strallc:3242568] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 18 04:17 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runElectrostaticsUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.93e-06)

Running unit tests ...

[strallc:3242575] *** Process received signal ***
[strallc:3242575] Signal: Floating point exception (8)
[strallc:3242575] Signal code: Invalid floating point operation (7)
[strallc:3242575] Failing at address: 0x7f9b10948120
[strallc:3242575] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9b15c42520]
[strallc:3242575] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9b10948120]
[strallc:3242575] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9b108c8c1a]
[strallc:3242575] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9b109683e3]
[strallc:3242575] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9b10664a13]
[strallc:3242575] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9b10720ce5]
[strallc:3242575] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9b10cf02c3]
[strallc:3242575] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9b10cf97f9]
[strallc:3242575] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9b10c9a628]
[strallc:3242575] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9b10c9dc2d]
[strallc:3242575] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9b10c9dea9]
[strallc:3242575] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9b16396d23]
[strallc:3242575] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9b16d4048f]
[strallc:3242575] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9b16d4fd75]
[strallc:3242575] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9b1f77cda5]
[strallc:3242575] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9b1f77d285]
[strallc:3242575] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5585d5c32748]
[strallc:3242575] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9b1f6221cb]
[strallc:3242575] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9b1f628183]
[strallc:3242575] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9b1f62a093]
[strallc:3242575] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9b1f62ac57]
[strallc:3242575] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5585d5c2d90f]
[strallc:3242575] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9b15c29d90]
[strallc:3242575] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9b15c29e40]
[strallc:3242575] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5585d5c2da05]
[strallc:3242575] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 18 04:17 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runElectroelasticUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.37e-06)

Running unit tests ...

[strallc:3242582] *** Process received signal ***
[strallc:3242582] Signal: Floating point exception (8)
[strallc:3242582] Signal code: Invalid floating point operation (7)
[strallc:3242582] Failing at address: 0x7ff8ac748120
[strallc:3242582] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff8b1a42520]
[strallc:3242582] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff8ac748120]
[strallc:3242582] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff8ac6c8c1a]
[strallc:3242582] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff8ac7683e3]
[strallc:3242582] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff8ac464a13]
[strallc:3242582] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff8ac520ce5]
[strallc:3242582] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff8acaf02c3]
[strallc:3242582] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff8acaf97f9]
[strallc:3242582] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff8aca9a628]
[strallc:3242582] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff8aca9dc2d]
[strallc:3242582] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff8aca9dea9]
[strallc:3242582] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff8b2596d23]
[strallc:3242582] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff8b2b1248f]
[strallc:3242582] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff8b2b21d75]
[strallc:3242582] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff8bb647da5]
[strallc:3242582] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff8bb648285]
[strallc:3242582] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55a3475e8ed3]
[strallc:3242582] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff8bb6141cb]
[strallc:3242582] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff8bb61a183]
[strallc:3242582] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff8bb61c093]
[strallc:3242582] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff8bb61cc57]
[strallc:3242582] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55a3475e6f5f]
[strallc:3242582] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff8b1a29d90]
[strallc:3242582] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff8b1a29e40]
[strallc:3242582] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55a3475e7055]
[strallc:3242582] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 18 04:17 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.16e-06)

Running unit tests ...

[strallc:3242589] *** Process received signal ***
[strallc:3242589] Signal: Floating point exception (8)
[strallc:3242589] Signal code: Invalid floating point operation (7)
[strallc:3242589] Failing at address: 0x7f7847948120
[strallc:3242589] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f784cc42520]
[strallc:3242589] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7847948120]
[strallc:3242589] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78478c8c1a]
[strallc:3242589] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78479683e3]
[strallc:3242589] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7847664a13]
[strallc:3242589] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7847720ce5]
[strallc:3242589] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7847cf02c3]
[strallc:3242589] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7847cf97f9]
[strallc:3242589] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7847c9a628]
[strallc:3242589] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7847c9dc2d]
[strallc:3242589] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7847c9dea9]
[strallc:3242589] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f784d773d23]
[strallc:3242589] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f784d7e848f]
[strallc:3242589] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f784d7f7d75]
[strallc:3242589] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f7856822540]
[strallc:3242589] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5629df820562]
[strallc:3242589] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f78567f11cb]
[strallc:3242589] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f78567f7183]
[strallc:3242589] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f78567f9093]
[strallc:3242589] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f78567f9c57]
[strallc:3242589] [20] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5629df81e84f]
[strallc:3242589] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f784cc29d90]
[strallc:3242589] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f784cc29e40]
[strallc:3242589] [23] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5629df81e945]
[strallc:3242589] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 18 04:17 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.52e-06)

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
             time for copying A into supernodes:                0.000034 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000081 s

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
[Passed] (0.000588 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000178 sec)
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
[Passed] (0.000146 sec)
[strallc:3242596] *** Process received signal ***
[strallc:3242596] Signal: Floating point exception (8)
[strallc:3242596] Signal code: Invalid floating point operation (7)
[strallc:3242596] Failing at address: 0x7fc61a348120
[strallc:3242596] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc61f842520]
[strallc:3242596] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc61a348120]
[strallc:3242596] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc61a2c8c1a]
[strallc:3242596] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc61a3683e3]
[strallc:3242596] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc61a064a13]
[strallc:3242596] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc61a120ce5]
[strallc:3242596] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc61a6f02c3]
[strallc:3242596] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc61a6f97f9]
[strallc:3242596] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc61a69a628]
[strallc:3242596] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc61a69dc2d]
[strallc:3242596] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc61a69dea9]
[strallc:3242596] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc620934d23]
[strallc:3242596] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc6209a948f]
[strallc:3242596] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc6209b8d75]
[strallc:3242596] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc62a044da5]
[strallc:3242596] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc62a045285]
[strallc:3242596] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5631b49fcb56]
[strallc:3242596] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc620ab91cb]
[strallc:3242596] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc620abf183]
[strallc:3242596] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc620ac1093]
[strallc:3242596] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc620ac1c57]
[strallc:3242596] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5631b49eefff]
[strallc:3242596] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc61f829d90]
[strallc:3242596] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc61f829e40]
[strallc:3242596] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5631b49ef0f5]
[strallc:3242596] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 18 04:17 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000209 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.07e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000116 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.17e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.46e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.14e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.02e-05 sec)
[strallc:3242603] *** Process received signal ***
[strallc:3242603] Signal: Floating point exception (8)
[strallc:3242603] Signal code: Invalid floating point operation (7)
[strallc:3242603] Failing at address: 0x7f12bf348120
[strallc:3242603] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f12c4c42520]
[strallc:3242603] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f12bf348120]
[strallc:3242603] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f12bf2c8c1a]
[strallc:3242603] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12bf3683e3]
[strallc:3242603] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f12bf064a13]
[strallc:3242603] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f12bf120ce5]
[strallc:3242603] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f12bf6f02c3]
[strallc:3242603] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f12bf6f97f9]
[strallc:3242603] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f12bf69a628]
[strallc:3242603] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f12bf69dc2d]
[strallc:3242603] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f12bf69dea9]
[strallc:3242603] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f12c5396d23]
[strallc:3242603] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f12c5d4048f]
[strallc:3242603] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f12c5d4fd75]
[strallc:3242603] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f12ced9cda5]
[strallc:3242603] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f12ced9d285]
[strallc:3242603] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55830fe67ca8]
[strallc:3242603] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f12c64b71cb]
[strallc:3242603] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f12c64bd183]
[strallc:3242603] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f12c64bf093]
[strallc:3242603] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f12c64bfc57]
[strallc:3242603] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55830fe5ee1f]
[strallc:3242603] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f12c4c29d90]
[strallc:3242603] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f12c4c29e40]
[strallc:3242603] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55830fe5ef15]
[strallc:3242603] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 18 04:17 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.78e-06)

Running unit tests ...

[strallc:3242610] *** Process received signal ***
[strallc:3242610] Signal: Floating point exception (8)
[strallc:3242610] Signal code: Invalid floating point operation (7)
[strallc:3242610] Failing at address: 0x7fdcd8948120
[strallc:3242610] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdcde242520]
[strallc:3242610] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdcd8948120]
[strallc:3242610] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdcd88c8c1a]
[strallc:3242610] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdcd89683e3]
[strallc:3242610] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdcd8664a13]
[strallc:3242610] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdcd8720ce5]
[strallc:3242610] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdcd8cf02c3]
[strallc:3242610] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdcd8cf97f9]
[strallc:3242610] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdcd8c9a628]
[strallc:3242610] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdcd8c9dc2d]
[strallc:3242610] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdcd8c9dea9]
[strallc:3242610] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdcded96d23]
[strallc:3242610] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdcdfa2148f]
[strallc:3242610] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdcdfa30d75]
[strallc:3242610] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fdce84fdda5]
[strallc:3242610] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fdce84fe285]
[strallc:3242610] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55c7d0f8b80f]
[strallc:3242610] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdcdfb511cb]
[strallc:3242610] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdcdfb57183]
[strallc:3242610] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdcdfb59093]
[strallc:3242610] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdcdfb59c57]
[strallc:3242610] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55c7d0f87d5f]
[strallc:3242610] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdcde229d90]
[strallc:3242610] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdcde229e40]
[strallc:3242610] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55c7d0f87e55]
[strallc:3242610] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 18 04:17 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.84e-06)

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
             time for copying A into supernodes:                0.000038 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000045 s
             total time spent:                                  0.000052 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000008 s

TachoSolver: Release
====================
[Passed] (0.00818 sec)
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
[Passed] (0.00478 sec)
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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000105 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000038 s
             total time spent:                                  0.000040 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000086 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000021 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000090 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000072 s
             total time spent:                                  0.000087 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000018 s
             total time spent:                                  0.000020 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000069 s
             total time spent:                                  0.000084 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000086 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000003 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000020 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000018 s
             time for numeric solve:                            0.000012 s
             total time spent:                                  0.000030 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000014 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000024 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000013 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000047 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000016 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000038 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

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
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.598942e-13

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.770393e-13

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.685802e-13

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.460342e-13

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
[Passed] (0.0382 sec)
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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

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
             total time spent:                                  0.000007 s

TachoSolver: Release
====================
[Passed] (0.00466 sec)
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
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000010 s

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

TachoSolver: Release
====================
[Passed] (0.00398 sec)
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
             time for numeric factorization:                    0.000026 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000018 s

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
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000021 s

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000009 s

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.549468e-12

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.431190e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.732156e-12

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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000025 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.510462e-12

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
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000009 s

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
             total time spent:                                  0.000008 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.956324e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.745676e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.083168e-12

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
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.544341e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.991951e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.468718e-12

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
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.474287e-12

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
[Passed] (0.0199 sec)

Total Time: 0.0799 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.34 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 18 04:17 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.18e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.37e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.68e-05 sec)
[strallc:3242624] *** Process received signal ***
[strallc:3242624] Signal: Floating point exception (8)
[strallc:3242624] Signal code: Invalid floating point operation (7)
[strallc:3242624] Failing at address: 0x7f5e66f48120
[strallc:3242624] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5e6c242520]
[strallc:3242624] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5e66f48120]
[strallc:3242624] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5e66ec8c1a]
[strallc:3242624] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5e66f683e3]
[strallc:3242624] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5e66c64a13]
[strallc:3242624] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5e66d20ce5]
[strallc:3242624] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5e672f02c3]
[strallc:3242624] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5e672f97f9]
[strallc:3242624] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5e6729a628]
[strallc:3242624] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5e6729dc2d]
[strallc:3242624] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5e6729dea9]
[strallc:3242624] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5e6c8afd23]
[strallc:3242624] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5e6d37848f]
[strallc:3242624] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5e6d387d75]
[strallc:3242624] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5e75d22da5]
[strallc:3242624] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5e75d23285]
[strallc:3242624] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55ad02a565cb]
[strallc:3242624] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5e6d3e01cb]
[strallc:3242624] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5e6d3e6183]
[strallc:3242624] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5e6d3e8093]
[strallc:3242624] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5e6d3e8c57]
[strallc:3242624] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55ad02a4629f]
[strallc:3242624] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5e6c229d90]
[strallc:3242624] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5e6c229e40]
[strallc:3242624] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55ad02a46395]
[strallc:3242624] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 18 04:17 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.64e-06)

Running unit tests ...

[strallc:3242631] *** Process received signal ***
[strallc:3242631] Signal: Floating point exception (8)
[strallc:3242631] Signal code: Invalid floating point operation (7)
[strallc:3242631] Failing at address: 0x7ff9e1d48120
[strallc:3242631] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff9e7042520]
[strallc:3242631] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff9e1d48120]
[strallc:3242631] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff9e1cc8c1a]
[strallc:3242631] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff9e1d683e3]
[strallc:3242631] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff9e1a64a13]
[strallc:3242631] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff9e1b20ce5]
[strallc:3242631] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff9e20f02c3]
[strallc:3242631] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff9e20f97f9]
[strallc:3242631] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff9e209a628]
[strallc:3242631] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff9e209dc2d]
[strallc:3242631] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff9e209dea9]
[strallc:3242631] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff9e7b96d23]
[strallc:3242631] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff9e811248f]
[strallc:3242631] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff9e8121d75]
[strallc:3242631] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff9f0c35da5]
[strallc:3242631] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff9f0c36285]
[strallc:3242631] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559eebb3b828]
[strallc:3242631] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff9f0c021cb]
[strallc:3242631] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff9f0c08183]
[strallc:3242631] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff9f0c0a093]
[strallc:3242631] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff9f0c0ac57]
[strallc:3242631] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x559eebb1db2f]
[strallc:3242631] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff9e7029d90]
[strallc:3242631] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff9e7029e40]
[strallc:3242631] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x559eebb1dc25]
[strallc:3242631] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 18 04:17 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

Running unit tests ...

[strallc:3242638] *** Process received signal ***
[strallc:3242638] Signal: Floating point exception (8)
[strallc:3242638] Signal code: Invalid floating point operation (7)
[strallc:3242638] Failing at address: 0x7f0701f48120
[strallc:3242638] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0707842520]
[strallc:3242638] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0701f48120]
[strallc:3242638] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0701ec8c1a]
[strallc:3242638] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0701f683e3]
[strallc:3242638] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0701c64a13]
[strallc:3242638] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0701d20ce5]
[strallc:3242638] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f07022f02c3]
[strallc:3242638] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f07022f97f9]
[strallc:3242638] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f070229a628]
[strallc:3242638] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f070229dc2d]
[strallc:3242638] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f070229dea9]
[strallc:3242638] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libexodus.so.14(ex_create_int+0x83)[0x7f070905bd23]
[strallc:3242638] [12] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f07090d048f]
[strallc:3242638] [13] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f07090dfd75]
[strallc:3242638] [14] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0711b29da5]
[strallc:3242638] [15] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0711b2a285]
[strallc:3242638] [16] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x556420cd4033]
[strallc:3242638] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f07091e01cb]
[strallc:3242638] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f07091e6183]
[strallc:3242638] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f07091e8093]
[strallc:3242638] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-wx6nqu2gksnaiqzj7q3ssaw2x46igfby/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f07091e8c57]
[strallc:3242638] [21] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x556420ccbbef]
[strallc:3242638] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0707829d90]
[strallc:3242638] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0707829e40]
[strallc:3242638] [24] /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x556420ccbce5]
[strallc:3242638] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 18 04:17 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runTachoSolverUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.26e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.7925e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.1115e-05
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000022 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000074 s

ExternalInterface:: factorize time 9.7283e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000040 s
             total time spent:                                  0.000046 s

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

tacho:: solve time (10) = 0.000270474
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000002 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000004 s

results after refactoring (numeric only) matrix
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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000247965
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

ExternalInterface:: analyze time 1.8597e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 5.142e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000050 s

ExternalInterface:: factorize time 6.8126e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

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
             time for numeric solve:                            0.000001 s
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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

tacho:: solve time (10) = 0.000259353
tacho:: relative error = 3.03478e-16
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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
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
             total time spent:                                  0.000002 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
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

tacho:: solve time (10) = 0.000244776
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00149 sec)

Total Time: 0.00157 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.26 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 18 04:17 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests
"runMeshMapUnitTests" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.13e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0142 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00672 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00276 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00114 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00538 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.26e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (4.16e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.0036 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00341 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00322 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00124 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00373 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00345 sec)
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
        = rel_err(1, -7.77156e-16) = 1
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
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 0) = 1
          <= tol = 1e-12 : FAILED
 
 Check: rel_err(1.0, tOutField_host(i))
        = rel_err(1, 1) = 0
          <= tol = 1e-12 : passed
 [FAILED]  (0.00127 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00374 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.02 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.31 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[935,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.58 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 18 04:17 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-cdbebp6/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 18 04:17 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000123 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.1e-05 sec)

Total Time: 0.000666 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 18 04:17 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 18 04:17 MST
