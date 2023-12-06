Start testing: Dec 06 04:15 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.31e-06)

Running unit tests ...

[strallc:2473974] *** Process received signal ***
[strallc:2473974] Signal: Floating point exception (8)
[strallc:2473974] Signal code: Invalid floating point operation (7)
[strallc:2473974] Failing at address: 0x7f47b8148120
[strallc:2473974] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f47bd442520]
[strallc:2473974] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f47b8148120]
[strallc:2473974] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f47b80c8c1a]
[strallc:2473974] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f47b81683e3]
[strallc:2473974] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f47b7e64a13]
[strallc:2473974] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f47b7f20ce5]
[strallc:2473974] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f47b84f02c3]
[strallc:2473974] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f47b84f97f9]
[strallc:2473974] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f47b849a628]
[strallc:2473974] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f47b849dc2d]
[strallc:2473974] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f47b849dea9]
[strallc:2473974] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f47bdaafd23]
[strallc:2473974] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f47be57448f]
[strallc:2473974] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f47be583d75]
[strallc:2473974] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f47c6f06da5]
[strallc:2473974] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f47c6f07285]
[strallc:2473974] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoMathHelpersUnitTests(+0x68796)[0x56203e306796]
[strallc:2473974] [17] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x56203e3081ad]
[strallc:2473974] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f47be5e01cb]
[strallc:2473974] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f47be5e6183]
[strallc:2473974] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f47be5e8093]
[strallc:2473974] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f47be5e8c57]
[strallc:2473974] [22] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x56203e2deb7f]
[strallc:2473974] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f47bd429d90]
[strallc:2473974] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f47bd429e40]
[strallc:2473974] [25] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x56203e2dec75]
[strallc:2473974] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 06 04:15 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runBLASUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000102 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.92e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.000143 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (7.92e-06 sec)
[strallc:2473981] *** Process received signal ***
[strallc:2473981] Signal: Floating point exception (8)
[strallc:2473981] Signal code: Invalid floating point operation (7)
[strallc:2473981] Failing at address: 0x7fefe0748120
[strallc:2473981] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fefef642520]
[strallc:2473981] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fefe0748120]
[strallc:2473981] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fefe06c8c1a]
[strallc:2473981] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fefe07683e3]
[strallc:2473981] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fefe0464a13]
[strallc:2473981] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fefe0520ce5]
[strallc:2473981] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fefe0af02c3]
[strallc:2473981] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fefe0af97f9]
[strallc:2473981] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fefe0a9a628]
[strallc:2473981] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fefe0a9dc2d]
[strallc:2473981] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fefe0a9dea9]
[strallc:2473981] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fefefc4ed23]
[strallc:2473981] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7feff014048f]
[strallc:2473981] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7feff014fd75]
[strallc:2473981] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7feff08edda5]
[strallc:2473981] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7feff08ee285]
[strallc:2473981] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x56038bb26ca8]
[strallc:2473981] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7feff08ba1cb]
[strallc:2473981] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7feff08c0183]
[strallc:2473981] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7feff08c2093]
[strallc:2473981] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7feff08c2c57]
[strallc:2473981] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BLASUnitTests(main+0x4f)[0x56038bb249af]
[strallc:2473981] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fefef629d90]
[strallc:2473981] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fefef629e40]
[strallc:2473981] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BLASUnitTests(_start+0x25)[0x56038bb24aa5]
[strallc:2473981] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 06 04:15 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runElectroThermalUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

Running unit tests ...

[strallc:2473988] *** Process received signal ***
[strallc:2473988] Signal: Floating point exception (8)
[strallc:2473988] Signal code: Invalid floating point operation (7)
[strallc:2473988] Failing at address: 0x7ff9c2948120
[strallc:2473988] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff9c7c42520]
[strallc:2473988] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff9c2948120]
[strallc:2473988] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff9c28c8c1a]
[strallc:2473988] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff9c29683e3]
[strallc:2473988] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff9c2664a13]
[strallc:2473988] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff9c2720ce5]
[strallc:2473988] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff9c2cf02c3]
[strallc:2473988] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff9c2cf97f9]
[strallc:2473988] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff9c2c9a628]
[strallc:2473988] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff9c2c9dc2d]
[strallc:2473988] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff9c2c9dea9]
[strallc:2473988] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff9c8796d23]
[strallc:2473988] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff9d17c548f]
[strallc:2473988] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff9d17d4d75]
[strallc:2473988] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff9d18a5da5]
[strallc:2473988] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff9d18a6285]
[strallc:2473988] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x558c87972712]
[strallc:2473988] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff9d18721cb]
[strallc:2473988] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff9d1878183]
[strallc:2473988] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff9d187a093]
[strallc:2473988] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff9d187ac57]
[strallc:2473988] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x558c8797044f]
[strallc:2473988] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff9c7c29d90]
[strallc:2473988] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff9c7c29e40]
[strallc:2473988] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x558c87970545]
[strallc:2473988] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 06 04:15 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.74e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000312 sec)
[strallc:2473995] *** Process received signal ***
[strallc:2473995] Signal: Floating point exception (8)
[strallc:2473995] Signal code: Invalid floating point operation (7)
[strallc:2473995] Failing at address: 0x7fc36d748120
[strallc:2473995] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc372a42520]
[strallc:2473995] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc36d748120]
[strallc:2473995] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc36d6c8c1a]
[strallc:2473995] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc36d7683e3]
[strallc:2473995] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc36d464a13]
[strallc:2473995] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc36d520ce5]
[strallc:2473995] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc36daf02c3]
[strallc:2473995] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc36daf97f9]
[strallc:2473995] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc36da9a628]
[strallc:2473995] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc36da9dc2d]
[strallc:2473995] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc36da9dea9]
[strallc:2473995] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc373b27d23]
[strallc:2473995] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc373ba948f]
[strallc:2473995] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc373bb8d75]
[strallc:2473995] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc37c5e8da5]
[strallc:2473995] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc37c5e9285]
[strallc:2473995] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x56497d0dfd6e]
[strallc:2473995] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc373cb91cb]
[strallc:2473995] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc373cbf183]
[strallc:2473995] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc373cc1093]
[strallc:2473995] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc373cc1c57]
[strallc:2473995] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x56497d0db8df]
[strallc:2473995] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc372a29d90]
[strallc:2473995] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc372a29e40]
[strallc:2473995] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x56497d0db9d5]
[strallc:2473995] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 06 04:15 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6.3e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000193 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000138 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (5.76e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (9.52e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (5.26e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (4.91e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.84e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (4.91e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.92e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (6.58e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000209 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (8.41e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (7.79e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (7.55e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (7.79e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (7.75e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (7.25e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (8.03e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (7.22e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (7.07e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (7.02e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (6.96e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.94e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (6.96e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (6.97e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (6.93e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (7.03e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (6.94e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (6.93e-05 sec)

Total Time: 0.00275 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 06 04:15 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.65e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000259 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (2.28e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000199 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.0015 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000165 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00148 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000138 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000373 sec)

Total Time: 0.00432 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 06 04:15 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runMaterialBasisUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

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

[Passed] (0.000179 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000164 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000171 sec)

Total Time: 0.00118 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.19 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 06 04:15 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runReadDataUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.57e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (6.05e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (5.93e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.33e-05 sec)
[strallc:2474023] *** Process received signal ***
[strallc:2474023] Signal: Floating point exception (8)
[strallc:2474023] Signal code: Invalid floating point operation (7)
[strallc:2474023] Failing at address: 0x7fe6f7348120
[strallc:2474023] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe6fc642520]
[strallc:2474023] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe6f7348120]
[strallc:2474023] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe6f72c8c1a]
[strallc:2474023] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe6f73683e3]
[strallc:2474023] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe6f7064a13]
[strallc:2474023] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe6f7120ce5]
[strallc:2474023] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe6f76f02c3]
[strallc:2474023] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe6f76f97f9]
[strallc:2474023] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe6f769a628]
[strallc:2474023] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe6f769dc2d]
[strallc:2474023] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe6f769dea9]
[strallc:2474023] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe6fd196d23]
[strallc:2474023] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe705fb648f]
[strallc:2474023] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe705fc5d75]
[strallc:2474023] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe70613eda5]
[strallc:2474023] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe70613f285]
[strallc:2474023] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56221b7a6927]
[strallc:2474023] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe70610b1cb]
[strallc:2474023] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe706111183]
[strallc:2474023] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe706113093]
[strallc:2474023] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe706113c57]
[strallc:2474023] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ReadDataUnitTests(main+0x4f)[0x56221b7a257f]
[strallc:2474023] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe6fc629d90]
[strallc:2474023] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe6fc629e40]
[strallc:2474023] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ReadDataUnitTests(_start+0x25)[0x56221b7a2675]
[strallc:2474023] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 06 04:15 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.15e-06)

Running unit tests ...

[strallc:2474030] *** Process received signal ***
[strallc:2474030] Signal: Floating point exception (8)
[strallc:2474030] Signal code: Invalid floating point operation (7)
[strallc:2474030] Failing at address: 0x7fd419348120
[strallc:2474030] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd41e642520]
[strallc:2474030] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd419348120]
[strallc:2474030] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd4192c8c1a]
[strallc:2474030] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd4193683e3]
[strallc:2474030] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd419064a13]
[strallc:2474030] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd419120ce5]
[strallc:2474030] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd4196f02c3]
[strallc:2474030] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd4196f97f9]
[strallc:2474030] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd41969a628]
[strallc:2474030] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd41969dc2d]
[strallc:2474030] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd41969dea9]
[strallc:2474030] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd41ecafd23]
[strallc:2474030] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd41f77848f]
[strallc:2474030] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd41f787d75]
[strallc:2474030] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd428129da5]
[strallc:2474030] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd42812a285]
[strallc:2474030] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x5655378d3b82]
[strallc:2474030] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd41f7e01cb]
[strallc:2474030] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd41f7e6183]
[strallc:2474030] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd41f7e8093]
[strallc:2474030] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd41f7e8c57]
[strallc:2474030] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x5655378d13df]
[strallc:2474030] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd41e629d90]
[strallc:2474030] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd41e629e40]
[strallc:2474030] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x5655378d14d5]
[strallc:2474030] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 06 04:15 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runElementUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.76e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (9.55e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.96e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.73e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.43e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (3.49e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (3.55e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (6.79e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.37e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (4.46e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (3.27e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.97e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (7.06e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (6.93e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000227 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000252 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (2e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (4.33e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.7e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (4.93e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (3.92e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000201 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.6e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (3.04e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (3.45e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (3.38e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (8.98e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (4.2e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (8e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.71e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.87e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (1.21e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (4.34e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (3.31e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.67e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (5.9e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (3.38e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.51e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (4.21e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (3.37e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (4.02e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (3.86e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.79e-05 sec)
[strallc:2474037] *** Process received signal ***
[strallc:2474037] Signal: Floating point exception (8)
[strallc:2474037] Signal code: Invalid floating point operation (7)
[strallc:2474037] Failing at address: 0x7f203a548120
[strallc:2474037] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2048a42520]
[strallc:2474037] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f203a548120]
[strallc:2474037] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f203a4c8c1a]
[strallc:2474037] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f203a5683e3]
[strallc:2474037] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f203a264a13]
[strallc:2474037] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f203a320ce5]
[strallc:2474037] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f203a8f02c3]
[strallc:2474037] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f203a8f97f9]
[strallc:2474037] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f203a89a628]
[strallc:2474037] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f203a89dc2d]
[strallc:2474037] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f203a89dea9]
[strallc:2474037] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2048c92d23]
[strallc:2474037] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f204953548f]
[strallc:2474037] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2049544d75]
[strallc:2474037] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f20498cbda5]
[strallc:2474037] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f20498cc285]
[strallc:2474037] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5594469079a8]
[strallc:2474037] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f20497711cb]
[strallc:2474037] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2049777183]
[strallc:2474037] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2049779093]
[strallc:2474037] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2049779c57]
[strallc:2474037] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElementUnitTests(main+0x4f)[0x5594468dde9f]
[strallc:2474037] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2048a29d90]
[strallc:2474037] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2048a29e40]
[strallc:2474037] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElementUnitTests(_start+0x25)[0x5594468ddf95]
[strallc:2474037] *** End of error message ***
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
"runElementUnitTests" end time: Dec 06 04:15 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.09e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000682 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000168 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (6.44e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1.69e-05 sec)

Total Time: 0.00109 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 06 04:15 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runTensorNormUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.22e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000349 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000124 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (9.91e-05 sec)

Total Time: 0.000712 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 06 04:15 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.57e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.33e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.59e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.42e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (9.34e-06 sec)

Total Time: 0.000132 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 06 04:15 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runThermostaticUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.25e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000188 sec)
[strallc:2474065] *** Process received signal ***
[strallc:2474065] Signal: Floating point exception (8)
[strallc:2474065] Signal code: Invalid floating point operation (7)
[strallc:2474065] Failing at address: 0x7f15eab48120
[strallc:2474065] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f15efe42520]
[strallc:2474065] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f15eab48120]
[strallc:2474065] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f15eaac8c1a]
[strallc:2474065] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f15eab683e3]
[strallc:2474065] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f15ea864a13]
[strallc:2474065] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f15ea920ce5]
[strallc:2474065] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f15eaef02c3]
[strallc:2474065] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f15eaef97f9]
[strallc:2474065] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f15eae9a628]
[strallc:2474065] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f15eae9dc2d]
[strallc:2474065] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f15eae9dea9]
[strallc:2474065] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f15f0996d23]
[strallc:2474065] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f15f0f1248f]
[strallc:2474065] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f15f0f21d75]
[strallc:2474065] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f15f9a46da5]
[strallc:2474065] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f15f9a47285]
[strallc:2474065] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55fe3c45ec68]
[strallc:2474065] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f15f9a131cb]
[strallc:2474065] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f15f9a19183]
[strallc:2474065] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f15f9a1b093]
[strallc:2474065] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f15f9a1bc57]
[strallc:2474065] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55fe3c44e22f]
[strallc:2474065] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f15efe29d90]
[strallc:2474065] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f15efe29e40]
[strallc:2474065] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55fe3c44e325]
[strallc:2474065] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 06 04:15 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runElastostaticUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.11e-06)

Running unit tests ...

[strallc:2474072] *** Process received signal ***
[strallc:2474072] Signal: Floating point exception (8)
[strallc:2474072] Signal code: Invalid floating point operation (7)
[strallc:2474072] Failing at address: 0x7f9852d48120
[strallc:2474072] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9858042520]
[strallc:2474072] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9852d48120]
[strallc:2474072] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9852cc8c1a]
[strallc:2474072] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9852d683e3]
[strallc:2474072] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9852a64a13]
[strallc:2474072] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9852b20ce5]
[strallc:2474072] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f98530f02c3]
[strallc:2474072] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f98530f97f9]
[strallc:2474072] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f985309a628]
[strallc:2474072] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f985309dc2d]
[strallc:2474072] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f985309dea9]
[strallc:2474072] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9858b96d23]
[strallc:2474072] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f985913248f]
[strallc:2474072] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9859141d75]
[strallc:2474072] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9861c69da5]
[strallc:2474072] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9861c6a285]
[strallc:2474072] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x563c00159323]
[strallc:2474072] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9861c361cb]
[strallc:2474072] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9861c3c183]
[strallc:2474072] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9861c3e093]
[strallc:2474072] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9861c3ec57]
[strallc:2474072] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticUnitTests(main+0x4f)[0x563c0014911f]
[strallc:2474072] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9858029d90]
[strallc:2474072] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9858029e40]
[strallc:2474072] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticUnitTests(_start+0x25)[0x563c00149215]
[strallc:2474072] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 06 04:15 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.07e-06)

Running unit tests ...

[strallc:2474079] *** Process received signal ***
[strallc:2474079] Signal: Floating point exception (8)
[strallc:2474079] Signal code: Invalid floating point operation (7)
[strallc:2474079] Failing at address: 0x7fc16d348120
[strallc:2474079] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc172642520]
[strallc:2474079] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc16d348120]
[strallc:2474079] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc16d2c8c1a]
[strallc:2474079] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc16d3683e3]
[strallc:2474079] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc16d064a13]
[strallc:2474079] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc16d120ce5]
[strallc:2474079] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc16d6f02c3]
[strallc:2474079] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc16d6f97f9]
[strallc:2474079] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc16d69a628]
[strallc:2474079] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc16d69dc2d]
[strallc:2474079] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc16d69dea9]
[strallc:2474079] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc172cafd23]
[strallc:2474079] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc17377848f]
[strallc:2474079] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc173787d75]
[strallc:2474079] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc17c122da5]
[strallc:2474079] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc17c123285]
[strallc:2474079] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55d929371273]
[strallc:2474079] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc1737e01cb]
[strallc:2474079] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc1737e6183]
[strallc:2474079] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc1737e8093]
[strallc:2474079] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc1737e8c57]
[strallc:2474079] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55d92935c95f]
[strallc:2474079] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc172629d90]
[strallc:2474079] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc172629e40]
[strallc:2474079] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55d92935ca55]
[strallc:2474079] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 06 04:15 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runThermoelasticUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

[strallc:2474086] *** Process received signal ***
[strallc:2474086] Signal: Floating point exception (8)
[strallc:2474086] Signal code: Invalid floating point operation (7)
[strallc:2474086] Failing at address: 0x7f7645f48120
[strallc:2474086] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f764b242520]
[strallc:2474086] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7645f48120]
[strallc:2474086] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7645ec8c1a]
[strallc:2474086] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7645f683e3]
[strallc:2474086] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7645c64a13]
[strallc:2474086] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7645d20ce5]
[strallc:2474086] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f76462f02c3]
[strallc:2474086] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f76462f97f9]
[strallc:2474086] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f764629a628]
[strallc:2474086] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f764629dc2d]
[strallc:2474086] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f764629dea9]
[strallc:2474086] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f764c334d23]
[strallc:2474086] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f764c3a948f]
[strallc:2474086] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f764c3b8d75]
[strallc:2474086] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f7654dff540]
[strallc:2474086] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x5565c12e8c89]
[strallc:2474086] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f764c4b91cb]
[strallc:2474086] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f764c4bf183]
[strallc:2474086] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f764c4c1093]
[strallc:2474086] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f764c4c1c57]
[strallc:2474086] [20] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x5565c12e590f]
[strallc:2474086] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f764b229d90]
[strallc:2474086] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f764b229e40]
[strallc:2474086] [23] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x5565c12e5a05]
[strallc:2474086] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 06 04:15 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runAugLagStressUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.03e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.93e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.59e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.98e-05 sec)
[strallc:2474093] *** Process received signal ***
[strallc:2474093] Signal: Floating point exception (8)
[strallc:2474093] Signal code: Invalid floating point operation (7)
[strallc:2474093] Failing at address: 0x7f5d65548120
[strallc:2474093] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5d6ae42520]
[strallc:2474093] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5d65548120]
[strallc:2474093] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5d654c8c1a]
[strallc:2474093] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5d655683e3]
[strallc:2474093] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5d65264a13]
[strallc:2474093] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5d65320ce5]
[strallc:2474093] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5d658f02c3]
[strallc:2474093] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5d658f97f9]
[strallc:2474093] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5d6589a628]
[strallc:2474093] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5d6589dc2d]
[strallc:2474093] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5d6589dea9]
[strallc:2474093] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5d6bf96d23]
[strallc:2474093] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5d6c65948f]
[strallc:2474093] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5d6c668d75]
[strallc:2474093] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5d75194da5]
[strallc:2474093] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5d75195285]
[strallc:2474093] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d0433b2138]
[strallc:2474093] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5d7503a1cb]
[strallc:2474093] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5d75040183]
[strallc:2474093] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5d75042093]
[strallc:2474093] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5d75042c57]
[strallc:2474093] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55d0433a879f]
[strallc:2474093] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5d6ae29d90]
[strallc:2474093] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5d6ae29e40]
[strallc:2474093] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55d0433a8895]
[strallc:2474093] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 06 04:15 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runElectrostaticsUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.03e-06)

Running unit tests ...

[strallc:2474100] *** Process received signal ***
[strallc:2474100] Signal: Floating point exception (8)
[strallc:2474100] Signal code: Invalid floating point operation (7)
[strallc:2474100] Failing at address: 0x7f0e19548120
[strallc:2474100] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0e1e842520]
[strallc:2474100] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0e19548120]
[strallc:2474100] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0e194c8c1a]
[strallc:2474100] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0e195683e3]
[strallc:2474100] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0e19264a13]
[strallc:2474100] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0e19320ce5]
[strallc:2474100] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0e198f02c3]
[strallc:2474100] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0e198f97f9]
[strallc:2474100] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0e1989a628]
[strallc:2474100] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0e1989dc2d]
[strallc:2474100] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0e1989dea9]
[strallc:2474100] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0e1f907d23]
[strallc:2474100] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0e1f98948f]
[strallc:2474100] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0e1f998d75]
[strallc:2474100] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0e283cbda5]
[strallc:2474100] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0e283cc285]
[strallc:2474100] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559cc411b748]
[strallc:2474100] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0e1fab91cb]
[strallc:2474100] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0e1fabf183]
[strallc:2474100] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0e1fac1093]
[strallc:2474100] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0e1fac1c57]
[strallc:2474100] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x559cc411690f]
[strallc:2474100] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0e1e829d90]
[strallc:2474100] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0e1e829e40]
[strallc:2474100] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x559cc4116a05]
[strallc:2474100] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 06 04:15 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runElectroelasticUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.09e-06)

Running unit tests ...

[strallc:2474107] *** Process received signal ***
[strallc:2474107] Signal: Floating point exception (8)
[strallc:2474107] Signal code: Invalid floating point operation (7)
[strallc:2474107] Failing at address: 0x7fc767d48120
[strallc:2474107] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc76d042520]
[strallc:2474107] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc767d48120]
[strallc:2474107] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc767cc8c1a]
[strallc:2474107] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc767d683e3]
[strallc:2474107] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc767a64a13]
[strallc:2474107] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc767b20ce5]
[strallc:2474107] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc7680f02c3]
[strallc:2474107] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc7680f97f9]
[strallc:2474107] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc76809a628]
[strallc:2474107] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc76809dc2d]
[strallc:2474107] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc76809dea9]
[strallc:2474107] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc76db96d23]
[strallc:2474107] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc776bb348f]
[strallc:2474107] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc776bc2d75]
[strallc:2474107] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc776c93da5]
[strallc:2474107] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc776c94285]
[strallc:2474107] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x561e424ceed3]
[strallc:2474107] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc776c601cb]
[strallc:2474107] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc776c66183]
[strallc:2474107] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc776c68093]
[strallc:2474107] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc776c68c57]
[strallc:2474107] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x561e424ccf5f]
[strallc:2474107] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc76d029d90]
[strallc:2474107] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc76d029e40]
[strallc:2474107] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x561e424cd055]
[strallc:2474107] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 06 04:15 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 06 04:15 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.66e-06)

Running unit tests ...

[strallc:2474114] *** Process received signal ***
[strallc:2474114] Signal: Floating point exception (8)
[strallc:2474114] Signal code: Invalid floating point operation (7)
[strallc:2474114] Failing at address: 0x7f1917548120
[strallc:2474114] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f191c842520]
[strallc:2474114] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1917548120]
[strallc:2474114] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f19174c8c1a]
[strallc:2474114] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f19175683e3]
[strallc:2474114] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1917264a13]
[strallc:2474114] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1917320ce5]
[strallc:2474114] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f19178f02c3]
[strallc:2474114] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f19178f97f9]
[strallc:2474114] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f191789a628]
[strallc:2474114] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f191789dc2d]
[strallc:2474114] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f191789dea9]
[strallc:2474114] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f191cf96d23]
[strallc:2474114] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f191d92048f]
[strallc:2474114] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f191d92fd75]
[strallc:2474114] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f1926370540]
[strallc:2474114] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x56111126a562]
[strallc:2474114] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f19262181cb]
[strallc:2474114] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f192621e183]
[strallc:2474114] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1926220093]
[strallc:2474114] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1926220c57]
[strallc:2474114] [20] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x56111126884f]
[strallc:2474114] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f191c829d90]
[strallc:2474114] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f191c829e40]
[strallc:2474114] [23] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x561111268945]
[strallc:2474114] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 06 04:16 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5.54e-06)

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
             time for copying A into supernodes:                0.000035 s
             time for numeric factorization:                    0.000292 s
             total time spent:                                  0.000327 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000014 s

TachoSolver: Release
====================
[Passed] (0.000915 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000218 sec)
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
             time for numeric factorization:                    0.000017 s
             total time spent:                                  0.000025 s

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
[Passed] (0.000237 sec)
[strallc:2474121] *** Process received signal ***
[strallc:2474121] Signal: Floating point exception (8)
[strallc:2474121] Signal code: Invalid floating point operation (7)
[strallc:2474121] Failing at address: 0x7fe681f48120
[strallc:2474121] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe687442520]
[strallc:2474121] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe681f48120]
[strallc:2474121] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe681ec8c1a]
[strallc:2474121] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe681f683e3]
[strallc:2474121] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe681c64a13]
[strallc:2474121] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe681d20ce5]
[strallc:2474121] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe6822f02c3]
[strallc:2474121] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe6822f97f9]
[strallc:2474121] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe68229a628]
[strallc:2474121] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe68229dc2d]
[strallc:2474121] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe68229dea9]
[strallc:2474121] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe687b96d23]
[strallc:2474121] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe691b9c48f]
[strallc:2474121] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe691babd75]
[strallc:2474121] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fe691c0eda5]
[strallc:2474121] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe691c0f285]
[strallc:2474121] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x55e7c3fc0b56]
[strallc:2474121] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe68862a1cb]
[strallc:2474121] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe688630183]
[strallc:2474121] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe688632093]
[strallc:2474121] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe688632c57]
[strallc:2474121] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x55e7c3fb2fff]
[strallc:2474121] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe687429d90]
[strallc:2474121] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe687429e40]
[strallc:2474121] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x55e7c3fb30f5]
[strallc:2474121] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 06 04:16 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.1e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000202 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.76e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00011 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.11e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.39e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.09e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (1.95e-05 sec)
[strallc:2474128] *** Process received signal ***
[strallc:2474128] Signal: Floating point exception (8)
[strallc:2474128] Signal code: Invalid floating point operation (7)
[strallc:2474128] Failing at address: 0x7fb333548120
[strallc:2474128] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb338e42520]
[strallc:2474128] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb333548120]
[strallc:2474128] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb3334c8c1a]
[strallc:2474128] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb3335683e3]
[strallc:2474128] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb333264a13]
[strallc:2474128] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb333320ce5]
[strallc:2474128] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb3338f02c3]
[strallc:2474128] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb3338f97f9]
[strallc:2474128] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb33389a628]
[strallc:2474128] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb33389dc2d]
[strallc:2474128] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb33389dea9]
[strallc:2474128] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb339f89d23]
[strallc:2474128] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb33a61a48f]
[strallc:2474128] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb33a629d75]
[strallc:2474128] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb34313fda5]
[strallc:2474128] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb343140285]
[strallc:2474128] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55adeac77ca8]
[strallc:2474128] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb342fe51cb]
[strallc:2474128] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb342feb183]
[strallc:2474128] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb342fed093]
[strallc:2474128] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb342fedc57]
[strallc:2474128] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55adeac6ee1f]
[strallc:2474128] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb338e29d90]
[strallc:2474128] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb338e29e40]
[strallc:2474128] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55adeac6ef15]
[strallc:2474128] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 06 04:16 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.27e-06)

Running unit tests ...

[strallc:2474135] *** Process received signal ***
[strallc:2474135] Signal: Floating point exception (8)
[strallc:2474135] Signal code: Invalid floating point operation (7)
[strallc:2474135] Failing at address: 0x7f45b2148120
[strallc:2474135] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f45b7a42520]
[strallc:2474135] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f45b2148120]
[strallc:2474135] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f45b20c8c1a]
[strallc:2474135] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f45b21683e3]
[strallc:2474135] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f45b1e64a13]
[strallc:2474135] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f45b1f20ce5]
[strallc:2474135] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f45b24f02c3]
[strallc:2474135] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f45b24f97f9]
[strallc:2474135] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f45b249a628]
[strallc:2474135] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f45b249dc2d]
[strallc:2474135] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f45b249dea9]
[strallc:2474135] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f45b8196d23]
[strallc:2474135] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f45b923148f]
[strallc:2474135] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f45b9240d75]
[strallc:2474135] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f45c1c6ada5]
[strallc:2474135] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f45c1c6b285]
[strallc:2474135] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55b8953ec80f]
[strallc:2474135] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f45b92b91cb]
[strallc:2474135] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f45b92bf183]
[strallc:2474135] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f45b92c1093]
[strallc:2474135] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f45b92c1c57]
[strallc:2474135] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b8953e8d5f]
[strallc:2474135] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f45b7a29d90]
[strallc:2474135] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f45b7a29e40]
[strallc:2474135] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b8953e8e55]
[strallc:2474135] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 06 04:16 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.75e-06)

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
             time for numeric factorization:                    0.000181 s
             total time spent:                                  0.000223 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000014 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.568375e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000058 s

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
[Passed] (0.00948 sec)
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
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000054 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000053 s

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
[Passed] (0.00579 sec)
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
             time for numeric factorization:                    0.000152 s
             total time spent:                                  0.000159 s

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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.917357e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000110 s
             total time spent:                                  0.000117 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000109 s
             total time spent:                                  0.000116 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.691871e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000134 s
             total time spent:                                  0.000141 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.736319e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000130 s
             total time spent:                                  0.000138 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.721818e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000127 s
             total time spent:                                  0.000135 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.501356e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000132 s
             total time spent:                                  0.000140 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.461187e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000126 s
             total time spent:                                  0.000133 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.499146e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000129 s
             total time spent:                                  0.000139 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.740789e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000129 s
             total time spent:                                  0.000136 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.438864e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000124 s
             total time spent:                                  0.000132 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.479469e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000127 s
             total time spent:                                  0.000134 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.473136e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000143 s
             total time spent:                                  0.000151 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.563666e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000101 s
             total time spent:                                  0.000108 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.729616e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000134 s
             total time spent:                                  0.000142 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.427309e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000134 s
             total time spent:                                  0.000141 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.651327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000133 s
             total time spent:                                  0.000140 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.530314e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000098 s
             total time spent:                                  0.000105 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.770167e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000104 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.931673e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000102 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.418283e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000096 s
             total time spent:                                  0.000103 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.891608e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000102 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.785468e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000099 s
             total time spent:                                  0.000108 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.718615e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000097 s
             total time spent:                                  0.000106 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.431903e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000104 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.811320e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000101 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.695407e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.81383813e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     7.72715225e-13
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.08961729e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     1.02199138e-10
1.00000000e-05     8.76490047e+00     8.76490046e+00     1.09695897e-09
1.00000000e-06     8.76490047e+00     8.76490047e+00     8.14009837e-09
TachoSolver: Release
====================
[Passed] (0.0273 sec)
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
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000041 s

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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.568375e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000005 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000039 s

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
[Passed] (0.00403 sec)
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
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000039 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000002 s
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
             time for numeric factorization:                    0.000034 s
             total time spent:                                  0.000040 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00397 sec)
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
             time for numeric factorization:                    0.000122 s
             total time spent:                                  0.000129 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.728574e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000104 s
             total time spent:                                  0.000111 s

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
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000104 s
             total time spent:                                  0.000111 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.491372e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000130 s
             total time spent:                                  0.000139 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.705450e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000102 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.800271e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000102 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.239785e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000102 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.367084e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000101 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.579183e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000098 s
             total time spent:                                  0.000105 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.382937e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000097 s
             total time spent:                                  0.000106 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.509794e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000103 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 2.286463e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000102 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.381628e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000103 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.530363e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000094 s
             total time spent:                                  0.000101 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 2.212922e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000124 s
             total time spent:                                  0.000134 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.394005e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000094 s
             total time spent:                                  0.000101 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.614331e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000102 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.400890e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000101 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.833725e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000104 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.505500e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000113 s
             total time spent:                                  0.000121 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.009954e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000098 s
             total time spent:                                  0.000105 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.752994e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000094 s
             total time spent:                                  0.000103 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.414919e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000095 s
             total time spent:                                  0.000104 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.608630e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000094 s
             total time spent:                                  0.000101 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.353526e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000094 s
             total time spent:                                  0.000103 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.982919e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000098 s
             total time spent:                                  0.000105 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.699070e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     9.16600129e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     2.06501483e-13
1.00000000e-03     2.24863477e+00     2.24863477e+00     2.56523691e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     2.33251640e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     1.88653404e-09
1.00000000e-06     2.24863477e+00     2.24863479e+00     1.41433967e-08
TachoSolver: Release
====================
[Passed] (0.0218 sec)

Total Time: 0.0725 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.32 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 06 04:16 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.51e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (7.9e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.76e-05 sec)
[strallc:2474149] *** Process received signal ***
[strallc:2474149] Signal: Floating point exception (8)
[strallc:2474149] Signal code: Invalid floating point operation (7)
[strallc:2474149] Failing at address: 0x7fce63148120
[strallc:2474149] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fce68442520]
[strallc:2474149] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fce63148120]
[strallc:2474149] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fce630c8c1a]
[strallc:2474149] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fce631683e3]
[strallc:2474149] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fce62e64a13]
[strallc:2474149] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fce62f20ce5]
[strallc:2474149] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fce634f02c3]
[strallc:2474149] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fce634f97f9]
[strallc:2474149] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fce6349a628]
[strallc:2474149] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fce6349dc2d]
[strallc:2474149] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7fce6349dea9]
[strallc:2474149] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7fce68f96d23]
[strallc:2474149] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fce6951248f]
[strallc:2474149] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fce69521d75]
[strallc:2474149] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fce72049da5]
[strallc:2474149] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fce7204a285]
[strallc:2474149] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x561c37baf5cb]
[strallc:2474149] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fce720161cb]
[strallc:2474149] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fce7201c183]
[strallc:2474149] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fce7201e093]
[strallc:2474149] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fce7201ec57]
[strallc:2474149] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x561c37b9f29f]
[strallc:2474149] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fce68429d90]
[strallc:2474149] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fce68429e40]
[strallc:2474149] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x561c37b9f395]
[strallc:2474149] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 06 04:16 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.09e-06)

Running unit tests ...

[strallc:2474156] *** Process received signal ***
[strallc:2474156] Signal: Floating point exception (8)
[strallc:2474156] Signal code: Invalid floating point operation (7)
[strallc:2474156] Failing at address: 0x7f1865d48120
[strallc:2474156] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f186b042520]
[strallc:2474156] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1865d48120]
[strallc:2474156] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1865cc8c1a]
[strallc:2474156] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1865d683e3]
[strallc:2474156] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1865a64a13]
[strallc:2474156] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1865b20ce5]
[strallc:2474156] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f18660f02c3]
[strallc:2474156] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f18660f97f9]
[strallc:2474156] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f186609a628]
[strallc:2474156] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f186609dc2d]
[strallc:2474156] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f186609dea9]
[strallc:2474156] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f186b796d23]
[strallc:2474156] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f186c16a48f]
[strallc:2474156] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f186c179d75]
[strallc:2474156] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1874bbbda5]
[strallc:2474156] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1874bbc285]
[strallc:2474156] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563261381828]
[strallc:2474156] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f186c2b91cb]
[strallc:2474156] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f186c2bf183]
[strallc:2474156] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f186c2c1093]
[strallc:2474156] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f186c2c1c57]
[strallc:2474156] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x563261363b2f]
[strallc:2474156] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f186b029d90]
[strallc:2474156] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f186b029e40]
[strallc:2474156] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x563261363c25]
[strallc:2474156] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 06 04:16 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

[strallc:2474163] *** Process received signal ***
[strallc:2474163] Signal: Floating point exception (8)
[strallc:2474163] Signal code: Invalid floating point operation (7)
[strallc:2474163] Failing at address: 0x7f2a07148120
[strallc:2474163] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2a0ca42520]
[strallc:2474163] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2a07148120]
[strallc:2474163] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2a070c8c1a]
[strallc:2474163] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2a071683e3]
[strallc:2474163] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2a06e64a13]
[strallc:2474163] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-2oomubuh4om4xthzm34hyl7rcmrixqba/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2a06f20ce5]
[strallc:2474163] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2a074f02c3]
[strallc:2474163] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2a074f97f9]
[strallc:2474163] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2a0749a628]
[strallc:2474163] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2a0749dc2d]
[strallc:2474163] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-v3ks5w2hcmrh3qugm5izfv6kwhbxplhp/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2a0749dea9]
[strallc:2474163] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2a0d196d23]
[strallc:2474163] [12] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2a0e23148f]
[strallc:2474163] [13] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2a0e240d75]
[strallc:2474163] [14] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2a16bddda5]
[strallc:2474163] [15] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2a16bde285]
[strallc:2474163] [16] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x564dd6e38033]
[strallc:2474163] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2a0e2b91cb]
[strallc:2474163] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2a0e2bf183]
[strallc:2474163] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2a0e2c1093]
[strallc:2474163] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-gahn7zq5tv3x32ifoofeg6o2i24pjtne/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2a0e2c1c57]
[strallc:2474163] [21] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x564dd6e2fbef]
[strallc:2474163] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2a0ca29d90]
[strallc:2474163] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2a0ca29e40]
[strallc:2474163] [24] /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x564dd6e2fce5]
[strallc:2474163] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 06 04:16 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runTachoSolverUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.43e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.0432e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.718e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000021 s
             time for numeric factorization:                    0.000289 s
             total time spent:                                  0.000311 s

ExternalInterface:: factorize time 0.000330035
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000011 s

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

tacho:: solve time (10) = 0.000191793
tacho:: relative error = 7.00135e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000007 s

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

tacho:: solve time (10) = 0.000165766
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

ExternalInterface:: analyze time 1.3335e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.781e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000075 s
             total time spent:                                  0.000076 s

ExternalInterface:: factorize time 9.2179e-05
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

tacho:: solve time (10) = 0.000187162
tacho:: relative error = 1.59389e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000008 s
             total time spent:                                  0.000009 s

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

tacho:: solve time (10) = 0.000166235
tacho:: relative error = 3.2392e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00138 sec)

Total Time: 0.00146 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 06 04:16 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.3-zt4nigg6mdmliiiirz6lxtzwr77wa7w6/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests
"runMeshMapUnitTests" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.52e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0146 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00684 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00114 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00538 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.89e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.9e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00353 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00341 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00337 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00121 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00375 sec)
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
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00368 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.212 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.16 sec)

The following tests FAILED:
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.46 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[47510,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.72 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 06 04:16 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-qwnnv35/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 06 04:16 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.7e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (3e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000117 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.8e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.6e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.5e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.7e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.1e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.9e-05 sec)

Total Time: 0.000646 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 06 04:16 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 06 04:16 MST
