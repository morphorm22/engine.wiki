Start testing: Dec 19 07:07 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.17e-06)

Running unit tests ...

[strallc:1431042] *** Process received signal ***
[strallc:1431042] Signal: Floating point exception (8)
[strallc:1431042] Signal code: Invalid floating point operation (7)
[strallc:1431042] Failing at address: 0x7f1a4a948120
[strallc:1431042] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1ab2842520]
[strallc:1431042] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1a4a948120]
[strallc:1431042] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1a4a8c8c1a]
[strallc:1431042] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1a4a9683e3]
[strallc:1431042] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1a4a664a13]
[strallc:1431042] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1a4a720ce5]
[strallc:1431042] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1a9c4b52c3]
[strallc:1431042] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1a9c4be7f9]
[strallc:1431042] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1a9c45f628]
[strallc:1431042] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1a9c462c2d]
[strallc:1431042] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1a9c462ea9]
[strallc:1431042] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1ab3f05d23]
[strallc:1431042] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1ab3390b0f]
[strallc:1431042] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1ab33a03e5]
[strallc:1431042] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1ad4fc335d]
[strallc:1431042] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1ad4fc3585]
[strallc:1431042] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoMathHelpersUnitTests(_ZN14PlatoUnitTests65_GLOBAL__N__a13aed63_24_PlatoMathHelpersTest_cpp_a2455230_142301318createSquareMatrixEv+0xfa)[0x55eb0303594a]
[strallc:1431042] [17] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55eb030371bd]
[strallc:1431042] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1ab3fc425b]
[strallc:1431042] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1ab3fca223]
[strallc:1431042] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1ab3fcc133]
[strallc:1431042] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1ab3fcccf7]
[strallc:1431042] [22] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55eb0300135f]
[strallc:1431042] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1ab2829d90]
[strallc:1431042] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1ab2829e40]
[strallc:1431042] [25] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55eb03001565]
[strallc:1431042] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runPlatoMathHelpersUnitTests" end time: Dec 19 07:07 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runBLASUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.94e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (0.000186 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (8.03e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (0.678 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.44e-05 sec)
[strallc:1431054] *** Process received signal ***
[strallc:1431054] Signal: Floating point exception (8)
[strallc:1431054] Signal code: Invalid floating point operation (7)
[strallc:1431054] Failing at address: 0x7f777af48120
[strallc:1431054] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f77fac42520]
[strallc:1431054] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f777af48120]
[strallc:1431054] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f777aec8c1a]
[strallc:1431054] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f777af683e3]
[strallc:1431054] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f777ac64a13]
[strallc:1431054] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f777ad20ce5]
[strallc:1431054] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f77a42b52c3]
[strallc:1431054] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f77a42be7f9]
[strallc:1431054] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f77a425f628]
[strallc:1431054] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f77a4262c2d]
[strallc:1431054] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f77a4262ea9]
[strallc:1431054] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f77fb292d23]
[strallc:1431054] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f77ffb49b0f]
[strallc:1431054] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f77ffb593e5]
[strallc:1431054] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7805da635d]
[strallc:1431054] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7805da6585]
[strallc:1431054] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55f054906da8]
[strallc:1431054] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7805d4925b]
[strallc:1431054] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7805d4f223]
[strallc:1431054] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7805d51133]
[strallc:1431054] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7805d51cf7]
[strallc:1431054] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BLASUnitTests(main+0x4f)[0x55f05490508f]
[strallc:1431054] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f77fac29d90]
[strallc:1431054] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f77fac29e40]
[strallc:1431054] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BLASUnitTests(_start+0x25)[0x55f054905295]
[strallc:1431054] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.81 sec
----------------------------------------------------------
Test Failed.
"runBLASUnitTests" end time: Dec 19 07:07 MST
"runBLASUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runElectroThermalUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.95e-06)

Running unit tests ...

[strallc:1431066] *** Process received signal ***
[strallc:1431066] Signal: Floating point exception (8)
[strallc:1431066] Signal code: Invalid floating point operation (7)
[strallc:1431066] Failing at address: 0x7f6fe7948120
[strallc:1431066] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f704f842520]
[strallc:1431066] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6fe7948120]
[strallc:1431066] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6fe78c8c1a]
[strallc:1431066] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6fe79683e3]
[strallc:1431066] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6fe7664a13]
[strallc:1431066] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6fe7720ce5]
[strallc:1431066] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f70394b52c3]
[strallc:1431066] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f70394be7f9]
[strallc:1431066] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f703945f628]
[strallc:1431066] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7039462c2d]
[strallc:1431066] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7039462ea9]
[strallc:1431066] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f704fecbd23]
[strallc:1431066] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f704ff49b0f]
[strallc:1431066] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f704ff593e5]
[strallc:1431066] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f7071e5335d]
[strallc:1431066] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7071e53585]
[strallc:1431066] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x56042495c0a2]
[strallc:1431066] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7050bc425b]
[strallc:1431066] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7050bca223]
[strallc:1431066] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7050bcc133]
[strallc:1431066] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7050bcccf7]
[strallc:1431066] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x5604249542ef]
[strallc:1431066] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f704f829d90]
[strallc:1431066] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f704f829e40]
[strallc:1431066] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x5604249544f5]
[strallc:1431066] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runElectroThermalUnitTests" end time: Dec 19 07:07 MST
"runElectroThermalUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.27e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000308 sec)
[strallc:1431078] *** Process received signal ***
[strallc:1431078] Signal: Floating point exception (8)
[strallc:1431078] Signal code: Invalid floating point operation (7)
[strallc:1431078] Failing at address: 0x7fa998148120
[strallc:1431078] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7faa00042520]
[strallc:1431078] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa998148120]
[strallc:1431078] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa9980c8c1a]
[strallc:1431078] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa9981683e3]
[strallc:1431078] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa997e64a13]
[strallc:1431078] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa997f20ce5]
[strallc:1431078] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa9e9cb52c3]
[strallc:1431078] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa9e9cbe7f9]
[strallc:1431078] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa9e9c5f628]
[strallc:1431078] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa9e9c62c2d]
[strallc:1431078] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa9e9c62ea9]
[strallc:1431078] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7faa00796d23]
[strallc:1431078] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7faa00b90b0f]
[strallc:1431078] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7faa00ba03e5]
[strallc:1431078] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7faa2273d35d]
[strallc:1431078] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7faa2273d585]
[strallc:1431078] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x559e6d15b408]
[strallc:1431078] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7faa226e025b]
[strallc:1431078] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7faa226e6223]
[strallc:1431078] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7faa226e8133]
[strallc:1431078] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7faa226e8cf7]
[strallc:1431078] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x559e6d1528ff]
[strallc:1431078] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7faa00029d90]
[strallc:1431078] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7faa00029e40]
[strallc:1431078] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x559e6d152b05]
[strallc:1431078] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runEllipticNitscheUnitTests" end time: Dec 19 07:07 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.82e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000165 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000104 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (1.87e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (4.84e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (2.36e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.27e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.65e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.44e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.71e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.28e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (3.1e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000109 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (4.19e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.92e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (3.69e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (3.87e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (3.85e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (3.56e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (3.92e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (3.59e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (3.51e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.44e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.43e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (3.41e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (3.43e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (3.42e-05 sec)

Total Time: 0.00151 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 19 07:07 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000377 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (7.94e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000247 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.000986 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000158 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.000979 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000118 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000438 sec)

Total Time: 0.00354 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.12 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 19 07:07 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runMaterialBasisUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.88e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000227 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (5.49e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.000131 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000112 sec)

Total Time: 0.000609 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 19 07:07 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runReadDataUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.34e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.44e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (1.97e-05 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.33e-05 sec)
[strallc:1431126] *** Process received signal ***
[strallc:1431126] Signal: Floating point exception (8)
[strallc:1431126] Signal code: Invalid floating point operation (7)
[strallc:1431126] Failing at address: 0x7f2ac1348120
[strallc:1431126] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2b29242520]
[strallc:1431126] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2ac1348120]
[strallc:1431126] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2ac12c8c1a]
[strallc:1431126] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2ac13683e3]
[strallc:1431126] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2ac1064a13]
[strallc:1431126] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2ac1120ce5]
[strallc:1431126] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2b12eb52c3]
[strallc:1431126] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2b12ebe7f9]
[strallc:1431126] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2b12e5f628]
[strallc:1431126] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2b12e62c2d]
[strallc:1431126] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2b12e62ea9]
[strallc:1431126] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2b4b82fd23]
[strallc:1431126] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2b2a549b0f]
[strallc:1431126] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2b2a5593e5]
[strallc:1431126] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f2b4b99735d]
[strallc:1431126] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2b4b997585]
[strallc:1431126] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56311115e3c7]
[strallc:1431126] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2b4b93a25b]
[strallc:1431126] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2b4b940223]
[strallc:1431126] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2b4b942133]
[strallc:1431126] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2b4b942cf7]
[strallc:1431126] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ReadDataUnitTests(main+0x4f)[0x563111158eef]
[strallc:1431126] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2b29229d90]
[strallc:1431126] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2b29229e40]
[strallc:1431126] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ReadDataUnitTests(_start+0x25)[0x5631111590f5]
[strallc:1431126] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.03 sec
----------------------------------------------------------
Test Failed.
"runReadDataUnitTests" end time: Dec 19 07:07 MST
"runReadDataUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.22e-06)

Running unit tests ...

[strallc:1431138] *** Process received signal ***
[strallc:1431138] Signal: Floating point exception (8)
[strallc:1431138] Signal code: Invalid floating point operation (7)
[strallc:1431138] Failing at address: 0x7fcc4c748120
[strallc:1431138] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fccb4642520]
[strallc:1431138] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcc4c748120]
[strallc:1431138] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcc4c6c8c1a]
[strallc:1431138] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcc4c7683e3]
[strallc:1431138] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcc4c464a13]
[strallc:1431138] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcc4c520ce5]
[strallc:1431138] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcc9e2b52c3]
[strallc:1431138] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcc9e2be7f9]
[strallc:1431138] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcc9e25f628]
[strallc:1431138] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcc9e262c2d]
[strallc:1431138] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcc9e262ea9]
[strallc:1431138] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fccb5cbdd23]
[strallc:1431138] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fccb5190b0f]
[strallc:1431138] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fccb51a03e5]
[strallc:1431138] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fccd6d5f35d]
[strallc:1431138] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fccd6d5f585]
[strallc:1431138] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xd4)[0x55d08bfa8e74]
[strallc:1431138] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fccb5dc425b]
[strallc:1431138] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fccb5dca223]
[strallc:1431138] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fccb5dcc133]
[strallc:1431138] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fccb5dcccf7]
[strallc:1431138] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55d08bfa4eef]
[strallc:1431138] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fccb4629d90]
[strallc:1431138] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fccb4629e40]
[strallc:1431138] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55d08bfa50f5]
[strallc:1431138] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runPlatoSpatialModelUnitTests" end time: Dec 19 07:07 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runElementUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.04e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (8.6e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.51e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (9.6e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (4.54e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.03e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (1.98e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4e-05 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (3.97e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (2.35e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.03e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (8.49e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (3.71e-05 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.0002 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000175 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.26e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (2.71e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (5.51e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.68e-05 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.79e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000135 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (7.53e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (6.69e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.52e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (1.98e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (3.93e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.36e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (3.61e-05 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (4.88e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.26e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (3.84e-05 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.34e-05 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.19e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (5.14e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (6.46e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.38e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (4.04e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.35e-05 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.18e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.58e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (5.37e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (8.07e-05 sec)
[strallc:1431150] *** Process received signal ***
[strallc:1431150] Signal: Floating point exception (8)
[strallc:1431150] Signal code: Invalid floating point operation (7)
[strallc:1431150] Failing at address: 0x7f1cca548120
[strallc:1431150] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1d53a42520]
[strallc:1431150] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1cca548120]
[strallc:1431150] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1cca4c8c1a]
[strallc:1431150] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1cca5683e3]
[strallc:1431150] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1cca264a13]
[strallc:1431150] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1cca320ce5]
[strallc:1431150] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1d1c0b52c3]
[strallc:1431150] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1d1c0be7f9]
[strallc:1431150] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1d1c05f628]
[strallc:1431150] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1d1c062c2d]
[strallc:1431150] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1d1c062ea9]
[strallc:1431150] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1d53c70d23]
[strallc:1431150] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1d54149b0f]
[strallc:1431150] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1d541593e5]
[strallc:1431150] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f1d54d4c35d]
[strallc:1431150] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1d54d4c585]
[strallc:1431150] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x91)[0x560099d1bcb1]
[strallc:1431150] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1d5489125b]
[strallc:1431150] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1d54897223]
[strallc:1431150] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1d54899133]
[strallc:1431150] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1d54899cf7]
[strallc:1431150] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElementUnitTests(main+0x4f)[0x560099ce098f]
[strallc:1431150] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1d53a29d90]
[strallc:1431150] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1d53a29e40]
[strallc:1431150] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElementUnitTests(_start+0x25)[0x560099ce0b95]
[strallc:1431150] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runElementUnitTests" end time: Dec 19 07:07 MST
"runElementUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.93e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000267 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (5.04e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (1.87e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (4.77e-06 sec)

Total Time: 0.000419 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.27 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 19 07:07 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runTensorNormUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.68e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000301 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (0.000166 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (0.000153 sec)

Total Time: 0.000721 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 19 07:07 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.09e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.69e-05 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.71e-05 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.59e-05 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.64e-05 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.29e-05 sec)

Total Time: 0.000308 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.10 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 19 07:07 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runThermostaticUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.54e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000149 sec)
[strallc:1431198] *** Process received signal ***
[strallc:1431198] Signal: Floating point exception (8)
[strallc:1431198] Signal code: Invalid floating point operation (7)
[strallc:1431198] Failing at address: 0x7fe66a948120
[strallc:1431198] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe6d2842520]
[strallc:1431198] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe66a948120]
[strallc:1431198] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe66a8c8c1a]
[strallc:1431198] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe66a9683e3]
[strallc:1431198] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe66a664a13]
[strallc:1431198] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe66a720ce5]
[strallc:1431198] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe6bc4b52c3]
[strallc:1431198] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe6bc4be7f9]
[strallc:1431198] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe6bc45f628]
[strallc:1431198] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe6bc462c2d]
[strallc:1431198] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe6bc462ea9]
[strallc:1431198] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe6d2ecbd23]
[strallc:1431198] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe6d2f49b0f]
[strallc:1431198] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe6d2f593e5]
[strallc:1431198] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fe6f4e5835d]
[strallc:1431198] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fe6f4e58585]
[strallc:1431198] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x564b4241d4f8]
[strallc:1431198] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe6d3bc425b]
[strallc:1431198] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe6d3bca223]
[strallc:1431198] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe6d3bcc133]
[strallc:1431198] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe6d3bcccf7]
[strallc:1431198] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermostaticUnitTests(main+0x4f)[0x564b4240b96f]
[strallc:1431198] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe6d2829d90]
[strallc:1431198] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe6d2829e40]
[strallc:1431198] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermostaticUnitTests(_start+0x25)[0x564b4240bb75]
[strallc:1431198] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runThermostaticUnitTests" end time: Dec 19 07:07 MST
"runThermostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runElastostaticUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.26e-06)

Running unit tests ...

[strallc:1431210] *** Process received signal ***
[strallc:1431210] Signal: Floating point exception (8)
[strallc:1431210] Signal code: Invalid floating point operation (7)
[strallc:1431210] Failing at address: 0x7f2c4cf48120
[strallc:1431210] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2cb4e42520]
[strallc:1431210] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2c4cf48120]
[strallc:1431210] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f2c4cec8c1a]
[strallc:1431210] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f2c4cf683e3]
[strallc:1431210] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2c4cc64a13]
[strallc:1431210] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2c4cd20ce5]
[strallc:1431210] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2c9eab52c3]
[strallc:1431210] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2c9eabe7f9]
[strallc:1431210] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2c9ea5f628]
[strallc:1431210] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2c9ea62c2d]
[strallc:1431210] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2c9ea62ea9]
[strallc:1431210] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2cb54cbd23]
[strallc:1431210] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2cb5549b0f]
[strallc:1431210] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2cb55593e5]
[strallc:1431210] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f2cd746d35d]
[strallc:1431210] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2cd746d585]
[strallc:1431210] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55b19e7691f3]
[strallc:1431210] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f2cb61c425b]
[strallc:1431210] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2cb61ca223]
[strallc:1431210] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f2cb61cc133]
[strallc:1431210] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f2cb61cccf7]
[strallc:1431210] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55b19e75713f]
[strallc:1431210] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2cb4e29d90]
[strallc:1431210] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2cb4e29e40]
[strallc:1431210] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55b19e757345]
[strallc:1431210] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runElastostaticUnitTests" end time: Dec 19 07:07 MST
"runElastostaticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.82e-06)

Running unit tests ...

[strallc:1431222] *** Process received signal ***
[strallc:1431222] Signal: Floating point exception (8)
[strallc:1431222] Signal code: Invalid floating point operation (7)
[strallc:1431222] Failing at address: 0x7fbef0948120
[strallc:1431222] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbf58842520]
[strallc:1431222] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbef0948120]
[strallc:1431222] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbef08c8c1a]
[strallc:1431222] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbef09683e3]
[strallc:1431222] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbef0664a13]
[strallc:1431222] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbef0720ce5]
[strallc:1431222] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbf424b52c3]
[strallc:1431222] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbf424be7f9]
[strallc:1431222] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbf4245f628]
[strallc:1431222] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbf42462c2d]
[strallc:1431222] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbf42462ea9]
[strallc:1431222] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbf59ee5d23]
[strallc:1431222] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbf59390b0f]
[strallc:1431222] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbf593a03e5]
[strallc:1431222] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fbf7af8f35d]
[strallc:1431222] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbf7af8f585]
[strallc:1431222] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x557107548863]
[strallc:1431222] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbf59fc425b]
[strallc:1431222] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbf59fca223]
[strallc:1431222] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbf59fcc133]
[strallc:1431222] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbf59fcccf7]
[strallc:1431222] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x557107534d5f]
[strallc:1431222] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbf58829d90]
[strallc:1431222] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbf58829e40]
[strallc:1431222] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x557107534f65]
[strallc:1431222] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runElastic_Tet10UnitTests" end time: Dec 19 07:07 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:03
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runThermoelasticUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2e-06)

Running unit tests ...

[strallc:1431234] *** Process received signal ***
[strallc:1431234] Signal: Floating point exception (8)
[strallc:1431234] Signal code: Invalid floating point operation (7)
[strallc:1431234] Failing at address: 0x7fb6efd48120
[strallc:1431234] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb757c42520]
[strallc:1431234] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb6efd48120]
[strallc:1431234] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb6efcc8c1a]
[strallc:1431234] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb6efd683e3]
[strallc:1431234] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb6efa64a13]
[strallc:1431234] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb6efb20ce5]
[strallc:1431234] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb7418b52c3]
[strallc:1431234] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb7418be7f9]
[strallc:1431234] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb74185f628]
[strallc:1431234] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb741862c2d]
[strallc:1431234] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb741862ea9]
[strallc:1431234] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb7582cbd23]
[strallc:1431234] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb758349b0f]
[strallc:1431234] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb7583593e5]
[strallc:1431234] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7fb77a26e605]
[strallc:1431234] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x84)[0x56297bd4e9e4]
[strallc:1431234] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb758fc425b]
[strallc:1431234] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb758fca223]
[strallc:1431234] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb758fcc133]
[strallc:1431234] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb758fcccf7]
[strallc:1431234] [20] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x56297bd4a37f]
[strallc:1431234] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb757c29d90]
[strallc:1431234] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb757c29e40]
[strallc:1431234] [23] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x56297bd4a585]
[strallc:1431234] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runThermoelasticUnitTests" end time: Dec 19 07:07 MST
"runThermoelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runAugLagStressUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.03e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (0.000128 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (8.34e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (9.95e-05 sec)
[strallc:1431246] *** Process received signal ***
[strallc:1431246] Signal: Floating point exception (8)
[strallc:1431246] Signal code: Invalid floating point operation (7)
[strallc:1431246] Failing at address: 0x7fa890348120
[strallc:1431246] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa8ee642520]
[strallc:1431246] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa890348120]
[strallc:1431246] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa8902c8c1a]
[strallc:1431246] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa8903683e3]
[strallc:1431246] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa890064a13]
[strallc:1431246] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa890120ce5]
[strallc:1431246] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa8de0b52c3]
[strallc:1431246] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa8de0be7f9]
[strallc:1431246] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa8de05f628]
[strallc:1431246] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa8de062c2d]
[strallc:1431246] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa8de062ea9]
[strallc:1431246] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa8f3ecbd23]
[strallc:1431246] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa8f3f49b0f]
[strallc:1431246] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa8f3f593e5]
[strallc:1431246] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fa91addd35d]
[strallc:1431246] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa91addd585]
[strallc:1431246] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55ec2d0ce80e]
[strallc:1431246] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa8f9dc425b]
[strallc:1431246] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa8f9dca223]
[strallc:1431246] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa8f9dcc133]
[strallc:1431246] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa8f9dcccf7]
[strallc:1431246] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55ec2d0bca6f]
[strallc:1431246] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa8ee629d90]
[strallc:1431246] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa8ee629e40]
[strallc:1431246] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55ec2d0bcc75]
[strallc:1431246] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressUnitTests" end time: Dec 19 07:07 MST
"runAugLagStressUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runElectrostaticsUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 8.04e-06)

Running unit tests ...

[strallc:1431258] *** Process received signal ***
[strallc:1431258] Signal: Floating point exception (8)
[strallc:1431258] Signal code: Invalid floating point operation (7)
[strallc:1431258] Failing at address: 0x7fd2de148120
[strallc:1431258] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd346042520]
[strallc:1431258] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd2de148120]
[strallc:1431258] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd2de0c8c1a]
[strallc:1431258] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd2de1683e3]
[strallc:1431258] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd2dde64a13]
[strallc:1431258] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd2ddf20ce5]
[strallc:1431258] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd32fcb52c3]
[strallc:1431258] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd32fcbe7f9]
[strallc:1431258] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd32fc5f628]
[strallc:1431258] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd32fc62c2d]
[strallc:1431258] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd32fc62ea9]
[strallc:1431258] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd3476c6d23]
[strallc:1431258] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd346b90b0f]
[strallc:1431258] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd346ba03e5]
[strallc:1431258] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fd36877135d]
[strallc:1431258] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd368771585]
[strallc:1431258] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5629cc09bb78]
[strallc:1431258] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd3477c425b]
[strallc:1431258] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd3477ca223]
[strallc:1431258] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd3477cc133]
[strallc:1431258] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd3477cccf7]
[strallc:1431258] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5629cc095caf]
[strallc:1431258] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd346029d90]
[strallc:1431258] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd346029e40]
[strallc:1431258] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5629cc095eb5]
[strallc:1431258] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runElectrostaticsUnitTests" end time: Dec 19 07:07 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runElectroelasticUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.85e-07)

Running unit tests ...

[strallc:1431270] *** Process received signal ***
[strallc:1431270] Signal: Floating point exception (8)
[strallc:1431270] Signal code: Invalid floating point operation (7)
[strallc:1431270] Failing at address: 0x7fed5a748120
[strallc:1431270] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fedc2642520]
[strallc:1431270] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fed5a748120]
[strallc:1431270] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fed5a6c8c1a]
[strallc:1431270] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fed5a7683e3]
[strallc:1431270] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fed5a464a13]
[strallc:1431270] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fed5a520ce5]
[strallc:1431270] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fedac2b52c3]
[strallc:1431270] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fedac2be7f9]
[strallc:1431270] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fedac25f628]
[strallc:1431270] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fedac262c2d]
[strallc:1431270] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fedac262ea9]
[strallc:1431270] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fedc2ccbd23]
[strallc:1431270] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fedc2d49b0f]
[strallc:1431270] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fedc2d593e5]
[strallc:1431270] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fede4c6435d]
[strallc:1431270] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fede4c64585]
[strallc:1431270] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc0)[0x55f23fca7960]
[strallc:1431270] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fedc39c425b]
[strallc:1431270] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fedc39ca223]
[strallc:1431270] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fedc39cc133]
[strallc:1431270] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fedc39cccf7]
[strallc:1431270] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55f23fca48ff]
[strallc:1431270] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fedc2629d90]
[strallc:1431270] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fedc2629e40]
[strallc:1431270] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55f23fca4b05]
[strallc:1431270] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runElectroelasticUnitTests" end time: Dec 19 07:07 MST
"runElectroelasticUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 19 07:07 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

[strallc:1431282] *** Process received signal ***
[strallc:1431282] Signal: Floating point exception (8)
[strallc:1431282] Signal code: Invalid floating point operation (7)
[strallc:1431282] Failing at address: 0x7f8e06b48120
[strallc:1431282] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8e6ea42520]
[strallc:1431282] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8e06b48120]
[strallc:1431282] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8e06ac8c1a]
[strallc:1431282] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8e06b683e3]
[strallc:1431282] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8e06864a13]
[strallc:1431282] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8e06920ce5]
[strallc:1431282] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8e586b52c3]
[strallc:1431282] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8e586be7f9]
[strallc:1431282] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8e5865f628]
[strallc:1431282] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8e58662c2d]
[strallc:1431282] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8e58662ea9]
[strallc:1431282] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8e6f0cbd23]
[strallc:1431282] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8e6f149b0f]
[strallc:1431282] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8e6f1593e5]
[strallc:1431282] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x145)[0x7f8e9108e605]
[strallc:1431282] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x83)[0x564883ba27c3]
[strallc:1431282] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8e6fdc425b]
[strallc:1431282] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8e6fdca223]
[strallc:1431282] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8e6fdcc133]
[strallc:1431282] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8e6fdcccf7]
[strallc:1431282] [20] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x564883b9f4cf]
[strallc:1431282] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8e6ea29d90]
[strallc:1431282] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8e6ea29e40]
[strallc:1431282] [23] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x564883b9f6d5]
[strallc:1431282] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runSolutionFunctionUnitTests" end time: Dec 19 07:08 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.94e-06)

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
             time for copying A into supernodes:                0.000065 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000110 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000012 s
             time for numeric solve:                            0.000052 s
             total time spent:                                  0.000065 s

TachoSolver: Release
====================
[Passed] (0.000971 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000312 sec)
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
             time for copying A into supernodes:                0.000013 s
             time for numeric factorization:                    0.000002 s
             total time spent:                                  0.000015 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000027 s

TachoSolver: Release
====================
[Passed] (0.000522 sec)
[strallc:1431294] *** Process received signal ***
[strallc:1431294] Signal: Floating point exception (8)
[strallc:1431294] Signal code: Invalid floating point operation (7)
[strallc:1431294] Failing at address: 0x7f70dfb48120
[strallc:1431294] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7145242520]
[strallc:1431294] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f70dfb48120]
[strallc:1431294] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f70dfac8c1a]
[strallc:1431294] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f70dfb683e3]
[strallc:1431294] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f70df864a13]
[strallc:1431294] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f70df920ce5]
[strallc:1431294] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7106cb52c3]
[strallc:1431294] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7106cbe7f9]
[strallc:1431294] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7106c5f628]
[strallc:1431294] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7106c62c2d]
[strallc:1431294] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7106c62ea9]
[strallc:1431294] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7145996d23]
[strallc:1431294] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7145d90b0f]
[strallc:1431294] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7145da03e5]
[strallc:1431294] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f716a57835d]
[strallc:1431294] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f716a578585]
[strallc:1431294] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5613449880f6]
[strallc:1431294] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f714953125b]
[strallc:1431294] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7149537223]
[strallc:1431294] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7149539133]
[strallc:1431294] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7149539cf7]
[strallc:1431294] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x56134496dadf]
[strallc:1431294] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7145229d90]
[strallc:1431294] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7145229e40]
[strallc:1431294] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x56134496dce5]
[strallc:1431294] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runSolverInterfaceUnitTests" end time: Dec 19 07:08 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.38e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000186 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (0.000122 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000183 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (0.000176 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (0.000163 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (0.000128 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (0.000122 sec)
[strallc:1431306] *** Process received signal ***
[strallc:1431306] Signal: Floating point exception (8)
[strallc:1431306] Signal code: Invalid floating point operation (7)
[strallc:1431306] Failing at address: 0x7fb84fd48120
[strallc:1431306] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb8ae042520]
[strallc:1431306] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb84fd48120]
[strallc:1431306] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb84fcc8c1a]
[strallc:1431306] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb84fd683e3]
[strallc:1431306] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb84fa64a13]
[strallc:1431306] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb84fb20ce5]
[strallc:1431306] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb89dab52c3]
[strallc:1431306] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb89dabe7f9]
[strallc:1431306] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb89da5f628]
[strallc:1431306] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb89da62c2d]
[strallc:1431306] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb89da62ea9]
[strallc:1431306] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb8b3905d23]
[strallc:1431306] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb8af349b0f]
[strallc:1431306] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb8af3593e5]
[strallc:1431306] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fb8da6b635d]
[strallc:1431306] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb8da6b6585]
[strallc:1431306] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x55cd040c0e09]
[strallc:1431306] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb8b39c425b]
[strallc:1431306] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb8b39ca223]
[strallc:1431306] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb8b39cc133]
[strallc:1431306] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb8b39cccf7]
[strallc:1431306] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55cd040b5e1f]
[strallc:1431306] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb8ae029d90]
[strallc:1431306] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb8ae029e40]
[strallc:1431306] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55cd040b6025]
[strallc:1431306] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.05 sec
----------------------------------------------------------
Test Failed.
"runAugLagStressCriterionUnitTests" end time: Dec 19 07:08 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.99e-06)

Running unit tests ...

[strallc:1431318] *** Process received signal ***
[strallc:1431318] Signal: Floating point exception (8)
[strallc:1431318] Signal code: Invalid floating point operation (7)
[strallc:1431318] Failing at address: 0x7f0446348120
[strallc:1431318] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f04a4642520]
[strallc:1431318] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0446348120]
[strallc:1431318] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f04462c8c1a]
[strallc:1431318] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f04463683e3]
[strallc:1431318] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0446064a13]
[strallc:1431318] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0446120ce5]
[strallc:1431318] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f04940b52c3]
[strallc:1431318] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f04940be7f9]
[strallc:1431318] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f049405f628]
[strallc:1431318] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0494062c2d]
[strallc:1431318] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0494062ea9]
[strallc:1431318] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f04a5996d23]
[strallc:1431318] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f04a9b49b0f]
[strallc:1431318] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f04a9b593e5]
[strallc:1431318] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f04d0d6635d]
[strallc:1431318] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f04d0d66585]
[strallc:1431318] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc5)[0x55f5d0132e95]
[strallc:1431318] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f04afd3125b]
[strallc:1431318] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f04afd37223]
[strallc:1431318] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f04afd39133]
[strallc:1431318] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f04afd39cf7]
[strallc:1431318] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55f5d0128fef]
[strallc:1431318] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f04a4629d90]
[strallc:1431318] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f04a4629e40]
[strallc:1431318] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55f5d01291f5]
[strallc:1431318] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runMultipointConstraintUnitTests" end time: Dec 19 07:08 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.74e-06)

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
             time for copying A into supernodes:                0.000074 s
             time for numeric factorization:                    0.000070 s
             total time spent:                                  0.000144 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000060 s
             total time spent:                                  0.000073 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000016 s
             time for numeric factorization:                    0.000020 s
             total time spent:                                  0.000036 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000020 s
             total time spent:                                  0.000030 s

TachoSolver: Release
====================
[Passed] (0.71 sec)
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
             time for copying A into supernodes:                0.000030 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000034 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000019 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0256 sec)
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
             time for copying A into supernodes:                0.000023 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000011 s
             time for numeric solve:                            0.000043 s
             total time spent:                                  0.000053 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.037962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000051 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 9.383432e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.530711e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.390774e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.215181e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000041 s
             total time spent:                                  0.000060 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.744327e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.734971e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 9.793742e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.504581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.869130e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.369002e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.412748e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.844956e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.625631e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.716630e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 2.120444e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000021 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000046 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.526422e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.472147e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000020 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.631246e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.746676e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852710e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.858538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000036 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.317341e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852722e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.755594e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852724e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.949211e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000026 s
             total time spent:                                  0.000045 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.307357e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.85824706e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     6.57252031e-13
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.53477231e-12
1.00000000e-04     8.76490047e+00     8.76490047e+00     8.44320169e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     8.00895350e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     6.95586344e-09
TachoSolver: Release
====================
[Passed] (0.217 sec)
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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000033 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000029 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 1.476201e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0309 sec)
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
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 0.000000e+00

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000018 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000028 s

TachoSolver: Release
====================
[Passed] (0.0252 sec)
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
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000048 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000039 s
             total time spent:                                  0.000049 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.031295e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e+00	Residual norm: 2.918039e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.365561e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e+00	Residual norm: 2.788399e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.802495e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e+00	Residual norm: 2.984357e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 1.707004e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e+00	Residual norm: 2.725061e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.355020e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000058 s
             total time spent:                                  0.000077 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e+00	Residual norm: 2.859209e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.505077e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.666483e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e+00	Residual norm: 2.865706e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.420953e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 1.653748e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e+00	Residual norm: 2.853371e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.727925e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000042 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.631761e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.828831e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000076 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000009 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e+00	Residual norm: 2.851426e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.699948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852787e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.857559e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852658e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.838717e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000019 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000044 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e+00	Residual norm: 2.852852e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.610344e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000074 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e+00	Residual norm: 2.852593e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.381626e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000033 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852729e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.562074e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000025 s
             total time spent:                                  0.000035 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852716e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.020163e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852736e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.496977e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852710e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644166e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.041328e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000075 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852722e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.035755e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852724e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.936069e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000024 s
             total time spent:                                  0.000034 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852721e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.471050e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     9.28590538e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     1.09645626e-12
1.00000000e-03     2.24863477e+00     2.24863477e+00     3.00950376e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     4.52522464e-11
1.00000000e-05     2.24863477e+00     2.24863477e+00     3.78506115e-11
1.00000000e-06     2.24863477e+00     2.24863478e+00     9.25841714e-09
TachoSolver: Release
====================
[Passed] (0.212 sec)

Total Time: 1.22 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   2.44 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 19 07:08 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.14e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (0.000154 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (9.6e-05 sec)
[strallc:1431342] *** Process received signal ***
[strallc:1431342] Signal: Floating point exception (8)
[strallc:1431342] Signal code: Invalid floating point operation (7)
[strallc:1431342] Failing at address: 0x7fc415348120
[strallc:1431342] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc47d242520]
[strallc:1431342] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc415348120]
[strallc:1431342] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc4152c8c1a]
[strallc:1431342] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc4153683e3]
[strallc:1431342] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc415064a13]
[strallc:1431342] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc415120ce5]
[strallc:1431342] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc466eb52c3]
[strallc:1431342] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc466ebe7f9]
[strallc:1431342] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc466e5f628]
[strallc:1431342] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc466e62c2d]
[strallc:1431342] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc466e62ea9]
[strallc:1431342] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc47e8e5d23]
[strallc:1431342] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc47dd90b0f]
[strallc:1431342] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc47dda03e5]
[strallc:1431342] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7fc49f98a35d]
[strallc:1431342] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc49f98a585]
[strallc:1431342] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x55778d23be0b]
[strallc:1431342] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc47e9c425b]
[strallc:1431342] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc47e9ca223]
[strallc:1431342] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc47e9cc133]
[strallc:1431342] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc47e9cccf7]
[strallc:1431342] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x55778d2252cf]
[strallc:1431342] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc47d229d90]
[strallc:1431342] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc47d229e40]
[strallc:1431342] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x55778d2254d5]
[strallc:1431342] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.04 sec
----------------------------------------------------------
Test Failed.
"runElastostaticTotalLagrangianUnitTests" end time: Dec 19 07:08 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

[strallc:1431354] *** Process received signal ***
[strallc:1431354] Signal: Floating point exception (8)
[strallc:1431354] Signal code: Invalid floating point operation (7)
[strallc:1431354] Failing at address: 0x7f6e8e148120
[strallc:1431354] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6ef6042520]
[strallc:1431354] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6e8e148120]
[strallc:1431354] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6e8e0c8c1a]
[strallc:1431354] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6e8e1683e3]
[strallc:1431354] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6e8de64a13]
[strallc:1431354] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6e8df20ce5]
[strallc:1431354] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6edfcb52c3]
[strallc:1431354] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6edfcbe7f9]
[strallc:1431354] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6edfc5f628]
[strallc:1431354] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6edfc62c2d]
[strallc:1431354] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6edfc62ea9]
[strallc:1431354] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6ef6bddd23]
[strallc:1431354] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6ef7349b0f]
[strallc:1431354] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6ef73593e5]
[strallc:1431354] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f6f187f035d]
[strallc:1431354] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6f187f0585]
[strallc:1431354] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x81)[0x56102b85dd01]
[strallc:1431354] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6f1866025b]
[strallc:1431354] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6f18666223]
[strallc:1431354] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6f18668133]
[strallc:1431354] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6f18668cf7]
[strallc:1431354] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x56102b83a97f]
[strallc:1431354] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6ef6029d90]
[strallc:1431354] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6ef6029e40]
[strallc:1431354] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x56102b83ab85]
[strallc:1431354] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 19 07:08 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.33e-06)

Running unit tests ...

[strallc:1431366] *** Process received signal ***
[strallc:1431366] Signal: Floating point exception (8)
[strallc:1431366] Signal code: Invalid floating point operation (7)
[strallc:1431366] Failing at address: 0x7f4bc5f48120
[strallc:1431366] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4c24242520]
[strallc:1431366] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4bc5f48120]
[strallc:1431366] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4bc5ec8c1a]
[strallc:1431366] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4bc5f683e3]
[strallc:1431366] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4bc5c64a13]
[strallc:1431366] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-agj7r4uy5ljczn3j7543mlyp4zfhjojg/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4bc5d20ce5]
[strallc:1431366] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f4c13cb52c3]
[strallc:1431366] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f4c13cbe7f9]
[strallc:1431366] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f4c13c5f628]
[strallc:1431366] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f4c13c62c2d]
[strallc:1431366] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kbxgiljvsmp3qligyquzet2bicc34d5h/lib/libnetcdf.so.19(nc__create+0x19)[0x7f4c13c62ea9]
[strallc:1431366] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4c25596d23]
[strallc:1431366] [12] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4c29749b0f]
[strallc:1431366] [13] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4c297593e5]
[strallc:1431366] [14] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x10d)[0x7f4c5094835d]
[strallc:1431366] [15] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f4c50948585]
[strallc:1431366] [16] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x563f47d22ad3]
[strallc:1431366] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4c508eb25b]
[strallc:1431366] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4c508f1223]
[strallc:1431366] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4c508f3133]
[strallc:1431366] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-m5cutumymxiuxucqzu6annxnt6vqgfde/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4c508f3cf7]
[strallc:1431366] [21] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x563f47d111ff]
[strallc:1431366] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4c24229d90]
[strallc:1431366] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4c24229e40]
[strallc:1431366] [24] /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x563f47d11405]
[strallc:1431366] *** End of error message ***
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun noticed that process rank 0 with PID 0 on node strallc exited on signal 8 (Floating point exception).
--------------------------------------------------------------------------
<end of output>
Test time =   3.06 sec
----------------------------------------------------------
Test Failed.
"runHelmholtzFilterUnitTests" end time: Dec 19 07:08 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:03
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runTachoSolverUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.56e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 7.9547e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.316e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000072 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000126 s

ExternalInterface:: factorize time 0.000151274
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000013 s
             time for numeric solve:                            0.000059 s
             total time spent:                                  0.000071 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

tacho:: solve time (10) = 0.000399153
tacho:: relative error = 7.6391e-16
tacho PASS 
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000012 s
             time for numeric factorization:                    0.000001 s
             total time spent:                                  0.000013 s

results after refactoring (numeric only) matrix
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000022 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000020 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000021 s

tacho:: solve time (10) = 0.000331751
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

ExternalInterface:: analyze time 4.8729e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.303e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000051 s

ExternalInterface:: factorize time 6.3493e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000041 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000377203
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000010 s
             total time spent:                                  0.000020 s

results after refactoring (numeric only) matrix
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000008 s
             time for numeric solve:                            0.000016 s
             total time spent:                                  0.000024 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000023 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000007 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000022 s

tacho:: solve time (10) = 0.000339789
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00233 sec)

Total Time: 0.00242 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   1.13 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 19 07:08 MST
"runTachoSolverUnitTests" time elapsed: 00:00:01
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-67ohpgcgpqcuiorotyhnpzcvjnecoyn5/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests
"runMeshMapUnitTests" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.58e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0122 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00767 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00466 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00224 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00664 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (0.000179 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (0.0001 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00624 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00619 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00574 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... [Passed] (0.00295 sec)
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00685 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00642 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00352 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00687 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.229 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.42 sec)

Total Time: 8.76 sec

Summary: total = 17, run = 17, passed = 17, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   9.90 sec
----------------------------------------------------------
Test Passed.
"runMeshMapUnitTests" end time: Dec 19 07:08 MST
"runMeshMapUnitTests" time elapsed: 00:00:09
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-qnpqh7y/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 19 07:08 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 5e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.5e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (7e-06 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000105 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.4e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.1e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.9e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.7e-05 sec)

Total Time: 0.000569 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 19 07:08 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 19 07:08 MST
