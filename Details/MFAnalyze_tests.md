Start testing: Dec 09 15:49 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 09 15:49 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

Running unit tests ...

[strallc:1047373] *** Process received signal ***
[strallc:1047373] Signal: Floating point exception (8)
[strallc:1047373] Signal code: Invalid floating point operation (7)
[strallc:1047373] Failing at address: 0x7f68cdf48120
[strallc:1047373] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f68d4a42520]
[strallc:1047373] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f68cdf48120]
[strallc:1047373] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f68cdec8c1a]
[strallc:1047373] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f68cdf683e3]
[strallc:1047373] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f68cdc64a13]
[strallc:1047373] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f68cdd20ce5]
[strallc:1047373] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f68cfaf12c3]
[strallc:1047373] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f68cfafa7f9]
[strallc:1047373] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f68cfa9b628]
[strallc:1047373] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f68cfa9ec2d]
[strallc:1047373] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f68cfa9eea9]
[strallc:1047373] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f68d50afd23]
[strallc:1047373] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f68d5b3948f]
[strallc:1047373] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f68d5b48d75]
[strallc:1047373] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f68de4d7da5]
[strallc:1047373] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f68de4d8285]
[strallc:1047373] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(+0x67796)[0x55a430f57796]
[strallc:1047373] [17] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x55a430f591ad]
[strallc:1047373] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f68d5be01cb]
[strallc:1047373] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f68d5be6183]
[strallc:1047373] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f68d5be8093]
[strallc:1047373] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f68d5be8c57]
[strallc:1047373] [22] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x55a430f2fb7f]
[strallc:1047373] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f68d4a29d90]
[strallc:1047373] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f68d4a29e40]
[strallc:1047373] [25] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x55a430f2fc75]
[strallc:1047373] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 09 15:49 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runBLASUnitTests" start time: Dec 09 15:49 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.67e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.76e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.26e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.42e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (4.69e-06 sec)
[strallc:1047379] *** Process received signal ***
[strallc:1047379] Signal: Floating point exception (8)
[strallc:1047379] Signal code: Invalid floating point operation (7)
[strallc:1047379] Failing at address: 0x7f5800d48120
[strallc:1047379] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5810442520]
[strallc:1047379] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5800d48120]
[strallc:1047379] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5800cc8c1a]
[strallc:1047379] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5800d683e3]
[strallc:1047379] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5800a64a13]
[strallc:1047379] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5800b20ce5]
[strallc:1047379] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f58018f12c3]
[strallc:1047379] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f58018fa7f9]
[strallc:1047379] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f580189b628]
[strallc:1047379] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f580189ec2d]
[strallc:1047379] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f580189eea9]
[strallc:1047379] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5810670d23]
[strallc:1047379] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5810b0148f]
[strallc:1047379] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5810b10d75]
[strallc:1047379] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f58116c8da5]
[strallc:1047379] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f58116c9285]
[strallc:1047379] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5630eaa37ca8]
[strallc:1047379] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f58116951cb]
[strallc:1047379] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f581169b183]
[strallc:1047379] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f581169d093]
[strallc:1047379] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f581169dc57]
[strallc:1047379] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests(main+0x4f)[0x5630eaa359af]
[strallc:1047379] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5810429d90]
[strallc:1047379] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5810429e40]
[strallc:1047379] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests(_start+0x25)[0x5630eaa35aa5]
[strallc:1047379] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 09 15:49 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElectroThermalUnitTests" start time: Dec 09 15:49 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.97e-06)

Running unit tests ...

[strallc:1047385] *** Process received signal ***
[strallc:1047385] Signal: Floating point exception (8)
[strallc:1047385] Signal code: Invalid floating point operation (7)
[strallc:1047385] Failing at address: 0x7f1d02948120
[strallc:1047385] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1d09442520]
[strallc:1047385] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1d02948120]
[strallc:1047385] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1d028c8c1a]
[strallc:1047385] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1d029683e3]
[strallc:1047385] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1d02664a13]
[strallc:1047385] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1d02720ce5]
[strallc:1047385] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1d044f12c3]
[strallc:1047385] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1d044fa7f9]
[strallc:1047385] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1d0449b628]
[strallc:1047385] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1d0449ec2d]
[strallc:1047385] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1d0449eea9]
[strallc:1047385] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1d09aafd23]
[strallc:1047385] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1d0a53948f]
[strallc:1047385] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1d0a548d75]
[strallc:1047385] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1d12ed1da5]
[strallc:1047385] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1d12ed2285]
[strallc:1047385] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55eb383a9712]
[strallc:1047385] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1d0a5e01cb]
[strallc:1047385] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1d0a5e6183]
[strallc:1047385] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1d0a5e8093]
[strallc:1047385] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1d0a5e8c57]
[strallc:1047385] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55eb383a744f]
[strallc:1047385] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1d09429d90]
[strallc:1047385] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1d09429e40]
[strallc:1047385] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55eb383a7545]
[strallc:1047385] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 09 15:49 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 09 15:49 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.5e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000321 sec)
[strallc:1047391] *** Process received signal ***
[strallc:1047391] Signal: Floating point exception (8)
[strallc:1047391] Signal code: Invalid floating point operation (7)
[strallc:1047391] Failing at address: 0x7fb03e748120
[strallc:1047391] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb045242520]
[strallc:1047391] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb03e748120]
[strallc:1047391] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb03e6c8c1a]
[strallc:1047391] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb03e7683e3]
[strallc:1047391] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb03e464a13]
[strallc:1047391] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb03e520ce5]
[strallc:1047391] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb0402f12c3]
[strallc:1047391] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb0402fa7f9]
[strallc:1047391] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb04029b628]
[strallc:1047391] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb04029ec2d]
[strallc:1047391] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb04029eea9]
[strallc:1047391] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb046314d23]
[strallc:1047391] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb04638948f]
[strallc:1047391] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb046398d75]
[strallc:1047391] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb04eddbda5]
[strallc:1047391] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb04eddc285]
[strallc:1047391] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x55689aee4d6e]
[strallc:1047391] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb0464b91cb]
[strallc:1047391] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb0464bf183]
[strallc:1047391] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb0464c1093]
[strallc:1047391] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb0464c1c57]
[strallc:1047391] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x55689aee08df]
[strallc:1047391] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb045229d90]
[strallc:1047391] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb045229e40]
[strallc:1047391] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x55689aee09d5]
[strallc:1047391] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 09 15:50 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.17e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000144 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000106 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.33e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.85e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.1e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.92e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.99e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.98e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.49e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.26e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000142 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.5e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.03e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.83e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (5.07e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.94e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.6e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.03e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.59e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.51e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.5e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.44e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.42e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.46e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.48e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.49e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.48e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.42e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.45e-05 sec)

Total Time: 0.00182 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 09 15:50 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.29e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000188 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.2e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000155 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00116 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.00012 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00113 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000108 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000286 sec)

Total Time: 0.0033 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 09 15:50 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runMaterialBasisUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.24e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000314 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000109 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (9.79e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000111 sec)

Total Time: 0.000741 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 09 15:50 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runReadDataUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.77e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (8.25e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.33e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.18e-05 sec)
[strallc:1047415] *** Process received signal ***
[strallc:1047415] Signal: Floating point exception (8)
[strallc:1047415] Signal code: Invalid floating point operation (7)
[strallc:1047415] Failing at address: 0x7ff4cab48120
[strallc:1047415] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff4d1642520]
[strallc:1047415] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff4cab48120]
[strallc:1047415] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff4caac8c1a]
[strallc:1047415] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff4cab683e3]
[strallc:1047415] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff4ca864a13]
[strallc:1047415] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff4ca920ce5]
[strallc:1047415] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff4cc6f12c3]
[strallc:1047415] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff4cc6fa7f9]
[strallc:1047415] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff4cc69b628]
[strallc:1047415] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff4cc69ec2d]
[strallc:1047415] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff4cc69eea9]
[strallc:1047415] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff4d1d8ad23]
[strallc:1047415] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff4d270148f]
[strallc:1047415] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff4d2710d75]
[strallc:1047415] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff4db01bda5]
[strallc:1047415] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff4db01c285]
[strallc:1047415] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5600a2c99927]
[strallc:1047415] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff4dafe81cb]
[strallc:1047415] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff4dafee183]
[strallc:1047415] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff4daff0093]
[strallc:1047415] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff4daff0c57]
[strallc:1047415] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests(main+0x4f)[0x5600a2c9557f]
[strallc:1047415] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff4d1629d90]
[strallc:1047415] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff4d1629e40]
[strallc:1047415] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests(_start+0x25)[0x5600a2c95675]
[strallc:1047415] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 09 15:50 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

[strallc:1047421] *** Process received signal ***
[strallc:1047421] Signal: Floating point exception (8)
[strallc:1047421] Signal code: Invalid floating point operation (7)
[strallc:1047421] Failing at address: 0x7f8b48d48120
[strallc:1047421] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8b4f842520]
[strallc:1047421] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8b48d48120]
[strallc:1047421] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8b48cc8c1a]
[strallc:1047421] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8b48d683e3]
[strallc:1047421] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8b48a64a13]
[strallc:1047421] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8b48b20ce5]
[strallc:1047421] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8b4a8f12c3]
[strallc:1047421] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8b4a8fa7f9]
[strallc:1047421] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8b4a89b628]
[strallc:1047421] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8b4a89ec2d]
[strallc:1047421] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8b4a89eea9]
[strallc:1047421] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8b50396d23]
[strallc:1047421] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8b593a948f]
[strallc:1047421] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8b593b8d75]
[strallc:1047421] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8b59488da5]
[strallc:1047421] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8b59489285]
[strallc:1047421] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x562ebac48b82]
[strallc:1047421] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8b594551cb]
[strallc:1047421] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8b5945b183]
[strallc:1047421] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8b5945d093]
[strallc:1047421] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8b5945dc57]
[strallc:1047421] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x562ebac463df]
[strallc:1047421] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8b4f829d90]
[strallc:1047421] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8b4f829e40]
[strallc:1047421] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x562ebac464d5]
[strallc:1047421] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 09 15:50 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElementUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.32e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.95e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.99e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (3.35e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.04e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.33e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.61e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.96e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.05e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.28e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.56e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (4.03e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.4e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.39e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000179 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000187 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.48e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.41e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.77e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.91e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000137 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.66e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.29e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.64e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.44e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.86e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (1.48e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.1e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.06e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.06e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.94e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.29e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.52e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.02e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.4e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.45e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.18e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.08e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.49e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.04e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.56e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (9.3e-05 sec)
[strallc:1047427] *** Process received signal ***
[strallc:1047427] Signal: Floating point exception (8)
[strallc:1047427] Signal code: Invalid floating point operation (7)
[strallc:1047427] Failing at address: 0x7f82ab948120
[strallc:1047427] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f82bb242520]
[strallc:1047427] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f82ab948120]
[strallc:1047427] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f82ab8c8c1a]
[strallc:1047427] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f82ab9683e3]
[strallc:1047427] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f82ab664a13]
[strallc:1047427] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f82ab720ce5]
[strallc:1047427] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f82ad0f12c3]
[strallc:1047427] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f82ad0fa7f9]
[strallc:1047427] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f82ad09b628]
[strallc:1047427] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f82ad09ec2d]
[strallc:1047427] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f82ad09eea9]
[strallc:1047427] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f82bb842d23]
[strallc:1047427] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f82bbd3748f]
[strallc:1047427] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f82bbd46d75]
[strallc:1047427] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f82bbfe5da5]
[strallc:1047427] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f82bbfe6285]
[strallc:1047427] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55cd94ae49a8]
[strallc:1047427] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f82bbe8b1cb]
[strallc:1047427] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f82bbe91183]
[strallc:1047427] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f82bbe93093]
[strallc:1047427] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f82bbe93c57]
[strallc:1047427] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests(main+0x4f)[0x55cd94abae9f]
[strallc:1047427] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f82bb229d90]
[strallc:1047427] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f82bb229e40]
[strallc:1047427] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests(_start+0x25)[0x55cd94abaf95]
[strallc:1047427] *** End of error message ***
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
"runElementUnitTests" end time: Dec 09 15:50 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.72e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000353 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (8.67e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (3.32e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (8.91e-06 sec)

Total Time: 0.000596 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 09 15:50 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runTensorNormUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.46e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.0003 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (9.74e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (7.56e-05 sec)

Total Time: 0.000585 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 09 15:50 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.82e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.05e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.14e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.26e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.34e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (1.04e-05 sec)

Total Time: 0.000114 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 09 15:50 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runThermostaticUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000326 sec)
[strallc:1047451] *** Process received signal ***
[strallc:1047451] Signal: Floating point exception (8)
[strallc:1047451] Signal code: Invalid floating point operation (7)
[strallc:1047451] Failing at address: 0x7ff418548120
[strallc:1047451] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff41f042520]
[strallc:1047451] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff418548120]
[strallc:1047451] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff4184c8c1a]
[strallc:1047451] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff4185683e3]
[strallc:1047451] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff418264a13]
[strallc:1047451] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff418320ce5]
[strallc:1047451] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff41a0f12c3]
[strallc:1047451] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff41a0fa7f9]
[strallc:1047451] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff41a09b628]
[strallc:1047451] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff41a09ec2d]
[strallc:1047451] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff41a09eea9]
[strallc:1047451] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff41fb96d23]
[strallc:1047451] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff42013248f]
[strallc:1047451] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff420141d75]
[strallc:1047451] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff428c62da5]
[strallc:1047451] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff428c63285]
[strallc:1047451] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5643f28fdc68]
[strallc:1047451] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff428c2f1cb]
[strallc:1047451] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff428c35183]
[strallc:1047451] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff428c37093]
[strallc:1047451] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff428c37c57]
[strallc:1047451] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5643f28ed22f]
[strallc:1047451] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff41f029d90]
[strallc:1047451] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff41f029e40]
[strallc:1047451] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5643f28ed325]
[strallc:1047451] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 09 15:50 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElastostaticUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.24e-06)

Running unit tests ...

[strallc:1047457] *** Process received signal ***
[strallc:1047457] Signal: Floating point exception (8)
[strallc:1047457] Signal code: Invalid floating point operation (7)
[strallc:1047457] Failing at address: 0x7f1261948120
[strallc:1047457] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1268442520]
[strallc:1047457] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1261948120]
[strallc:1047457] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f12618c8c1a]
[strallc:1047457] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12619683e3]
[strallc:1047457] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1261664a13]
[strallc:1047457] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1261720ce5]
[strallc:1047457] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f12634f12c3]
[strallc:1047457] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f12634fa7f9]
[strallc:1047457] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f126349b628]
[strallc:1047457] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f126349ec2d]
[strallc:1047457] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f126349eea9]
[strallc:1047457] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1268aafd23]
[strallc:1047457] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f126953948f]
[strallc:1047457] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1269548d75]
[strallc:1047457] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1271eddda5]
[strallc:1047457] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1271ede285]
[strallc:1047457] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55a469e98323]
[strallc:1047457] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f12695e01cb]
[strallc:1047457] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f12695e6183]
[strallc:1047457] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f12695e8093]
[strallc:1047457] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f12695e8c57]
[strallc:1047457] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55a469e8811f]
[strallc:1047457] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1268429d90]
[strallc:1047457] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1268429e40]
[strallc:1047457] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55a469e88215]
[strallc:1047457] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 09 15:50 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.04e-06)

Running unit tests ...

[strallc:1047463] *** Process received signal ***
[strallc:1047463] Signal: Floating point exception (8)
[strallc:1047463] Signal code: Invalid floating point operation (7)
[strallc:1047463] Failing at address: 0x7ff828348120
[strallc:1047463] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff82ee42520]
[strallc:1047463] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff828348120]
[strallc:1047463] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff8282c8c1a]
[strallc:1047463] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff8283683e3]
[strallc:1047463] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff828064a13]
[strallc:1047463] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff828120ce5]
[strallc:1047463] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff829ef12c3]
[strallc:1047463] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff829efa7f9]
[strallc:1047463] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff829e9b628]
[strallc:1047463] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff829e9ec2d]
[strallc:1047463] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff829e9eea9]
[strallc:1047463] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff82f996d23]
[strallc:1047463] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff83899a48f]
[strallc:1047463] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff8389a9d75]
[strallc:1047463] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff838a79da5]
[strallc:1047463] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff838a7a285]
[strallc:1047463] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x557bf511c273]
[strallc:1047463] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff838a461cb]
[strallc:1047463] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff838a4c183]
[strallc:1047463] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff838a4e093]
[strallc:1047463] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff838a4ec57]
[strallc:1047463] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x557bf510795f]
[strallc:1047463] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff82ee29d90]
[strallc:1047463] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff82ee29e40]
[strallc:1047463] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x557bf5107a55]
[strallc:1047463] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 09 15:50 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runThermoelasticUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.84e-06)

Running unit tests ...

[strallc:1047469] *** Process received signal ***
[strallc:1047469] Signal: Floating point exception (8)
[strallc:1047469] Signal code: Invalid floating point operation (7)
[strallc:1047469] Failing at address: 0x7f2576748120
[strallc:1047469] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f257d242520]
[strallc:1047469] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2576748120]
[strallc:1047469] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f25766c8c1a]
[strallc:1047469] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f25767683e3]
[strallc:1047469] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2576464a13]
[strallc:1047469] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2576520ce5]
[strallc:1047469] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f25782f12c3]
[strallc:1047469] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f25782fa7f9]
[strallc:1047469] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f257829b628]
[strallc:1047469] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f257829ec2d]
[strallc:1047469] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f257829eea9]
[strallc:1047469] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f257e315d23]
[strallc:1047469] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f2586b9448f]
[strallc:1047469] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2586ba3d75]
[strallc:1047469] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f2586d28540]
[strallc:1047469] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x563b6f18fc89]
[strallc:1047469] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f257e3e01cb]
[strallc:1047469] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f257e3e6183]
[strallc:1047469] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f257e3e8093]
[strallc:1047469] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f257e3e8c57]
[strallc:1047469] [20] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x563b6f18c90f]
[strallc:1047469] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f257d229d90]
[strallc:1047469] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f257d229e40]
[strallc:1047469] [23] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x563b6f18ca05]
[strallc:1047469] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 09 15:50 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runAugLagStressUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.77e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.78e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.18e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.78e-05 sec)
[strallc:1047475] *** Process received signal ***
[strallc:1047475] Signal: Floating point exception (8)
[strallc:1047475] Signal code: Invalid floating point operation (7)
[strallc:1047475] Failing at address: 0x7f9ea4b48120
[strallc:1047475] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9eab242520]
[strallc:1047475] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9ea4b48120]
[strallc:1047475] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9ea4ac8c1a]
[strallc:1047475] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9ea4b683e3]
[strallc:1047475] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9ea4864a13]
[strallc:1047475] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9ea4920ce5]
[strallc:1047475] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9ea5cf12c3]
[strallc:1047475] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9ea5cfa7f9]
[strallc:1047475] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9ea5c9b628]
[strallc:1047475] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9ea5c9ec2d]
[strallc:1047475] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9ea5c9eea9]
[strallc:1047475] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9eabd96d23]
[strallc:1047475] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9eaca9148f]
[strallc:1047475] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9eacaa0d75]
[strallc:1047475] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9eb54deda5]
[strallc:1047475] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9eb54df285]
[strallc:1047475] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f0f662f138]
[strallc:1047475] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9eacbe01cb]
[strallc:1047475] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9eacbe6183]
[strallc:1047475] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9eacbe8093]
[strallc:1047475] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9eacbe8c57]
[strallc:1047475] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55f0f662579f]
[strallc:1047475] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9eab229d90]
[strallc:1047475] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9eab229e40]
[strallc:1047475] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55f0f6625895]
[strallc:1047475] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 09 15:50 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElectrostaticsUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.55e-06)

Running unit tests ...

[strallc:1047481] *** Process received signal ***
[strallc:1047481] Signal: Floating point exception (8)
[strallc:1047481] Signal code: Invalid floating point operation (7)
[strallc:1047481] Failing at address: 0x7fd5def48120
[strallc:1047481] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd5e5a42520]
[strallc:1047481] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd5def48120]
[strallc:1047481] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd5deec8c1a]
[strallc:1047481] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd5def683e3]
[strallc:1047481] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd5dec64a13]
[strallc:1047481] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd5ded20ce5]
[strallc:1047481] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd5e0af12c3]
[strallc:1047481] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd5e0afa7f9]
[strallc:1047481] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd5e0a9b628]
[strallc:1047481] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd5e0a9ec2d]
[strallc:1047481] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd5e0a9eea9]
[strallc:1047481] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd5e6196d23]
[strallc:1047481] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd5e6b4048f]
[strallc:1047481] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd5e6b4fd75]
[strallc:1047481] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd5ef587da5]
[strallc:1047481] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd5ef588285]
[strallc:1047481] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557a27928748]
[strallc:1047481] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd5ef42d1cb]
[strallc:1047481] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd5ef433183]
[strallc:1047481] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd5ef435093]
[strallc:1047481] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd5ef435c57]
[strallc:1047481] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x557a2792390f]
[strallc:1047481] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd5e5a29d90]
[strallc:1047481] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd5e5a29e40]
[strallc:1047481] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x557a27923a05]
[strallc:1047481] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 09 15:50 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElectroelasticUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.15e-06)

Running unit tests ...

[strallc:1047487] *** Process received signal ***
[strallc:1047487] Signal: Floating point exception (8)
[strallc:1047487] Signal code: Invalid floating point operation (7)
[strallc:1047487] Failing at address: 0x7f5f2fb48120
[strallc:1047487] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5f36642520]
[strallc:1047487] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5f2fb48120]
[strallc:1047487] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5f2fac8c1a]
[strallc:1047487] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5f2fb683e3]
[strallc:1047487] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5f2f864a13]
[strallc:1047487] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5f2f920ce5]
[strallc:1047487] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5f316f12c3]
[strallc:1047487] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5f316fa7f9]
[strallc:1047487] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5f3169b628]
[strallc:1047487] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5f3169ec2d]
[strallc:1047487] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5f3169eea9]
[strallc:1047487] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5f37196d23]
[strallc:1047487] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5f3771248f]
[strallc:1047487] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5f37721d75]
[strallc:1047487] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5f4024ada5]
[strallc:1047487] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5f4024b285]
[strallc:1047487] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55691bcb9ed3]
[strallc:1047487] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5f402171cb]
[strallc:1047487] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5f4021d183]
[strallc:1047487] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5f4021f093]
[strallc:1047487] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5f4021fc57]
[strallc:1047487] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55691bcb7f5f]
[strallc:1047487] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5f36629d90]
[strallc:1047487] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5f36629e40]
[strallc:1047487] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55691bcb8055]
[strallc:1047487] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 09 15:50 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.79e-06)

Running unit tests ...

[strallc:1047493] *** Process received signal ***
[strallc:1047493] Signal: Floating point exception (8)
[strallc:1047493] Signal code: Invalid floating point operation (7)
[strallc:1047493] Failing at address: 0x7f8da9b48120
[strallc:1047493] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8db0642520]
[strallc:1047493] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8da9b48120]
[strallc:1047493] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8da9ac8c1a]
[strallc:1047493] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8da9b683e3]
[strallc:1047493] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8da9864a13]
[strallc:1047493] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8da9920ce5]
[strallc:1047493] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8dab6f12c3]
[strallc:1047493] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8dab6fa7f9]
[strallc:1047493] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8dab69b628]
[strallc:1047493] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8dab69ec2d]
[strallc:1047493] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8dab69eea9]
[strallc:1047493] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8db1728d23]
[strallc:1047493] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8db17a948f]
[strallc:1047493] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8db17b8d75]
[strallc:1047493] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f8dba1ed540]
[strallc:1047493] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x5602bcab0562]
[strallc:1047493] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8db18b91cb]
[strallc:1047493] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8db18bf183]
[strallc:1047493] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8db18c1093]
[strallc:1047493] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8db18c1c57]
[strallc:1047493] [20] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x5602bcaae84f]
[strallc:1047493] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8db0629d90]
[strallc:1047493] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8db0629e40]
[strallc:1047493] [23] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x5602bcaae945]
[strallc:1047493] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 09 15:50 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.24e-06)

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
             time for copying A into supernodes:                0.000029 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000072 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000038 s

TachoSolver: Release
====================
[Passed] (0.000553 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000168 sec)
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
[Passed] (0.000158 sec)
[strallc:1047499] *** Process received signal ***
[strallc:1047499] Signal: Floating point exception (8)
[strallc:1047499] Signal code: Invalid floating point operation (7)
[strallc:1047499] Failing at address: 0x7f7208548120
[strallc:1047499] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f720e842520]
[strallc:1047499] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7208548120]
[strallc:1047499] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f72084c8c1a]
[strallc:1047499] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f72085683e3]
[strallc:1047499] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7208264a13]
[strallc:1047499] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7208320ce5]
[strallc:1047499] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f72096f12c3]
[strallc:1047499] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f72096fa7f9]
[strallc:1047499] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f720969b628]
[strallc:1047499] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f720969ec2d]
[strallc:1047499] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f720969eea9]
[strallc:1047499] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f720eeafd23]
[strallc:1047499] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f721045048f]
[strallc:1047499] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f721045fd75]
[strallc:1047499] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7218f10da5]
[strallc:1047499] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7218f11285]
[strallc:1047499] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x56124c544b56]
[strallc:1047499] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f720f9511cb]
[strallc:1047499] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f720f957183]
[strallc:1047499] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f720f959093]
[strallc:1047499] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f720f959c57]
[strallc:1047499] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x56124c536fff]
[strallc:1047499] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f720e829d90]
[strallc:1047499] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f720e829e40]
[strallc:1047499] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x56124c5370f5]
[strallc:1047499] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 09 15:50 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.64e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000205 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (5.61e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000119 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.23e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.47e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.12e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.01e-05 sec)
[strallc:1047505] *** Process received signal ***
[strallc:1047505] Signal: Floating point exception (8)
[strallc:1047505] Signal code: Invalid floating point operation (7)
[strallc:1047505] Failing at address: 0x7f3f1db48120
[strallc:1047505] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3f24242520]
[strallc:1047505] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3f1db48120]
[strallc:1047505] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3f1dac8c1a]
[strallc:1047505] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3f1db683e3]
[strallc:1047505] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3f1d864a13]
[strallc:1047505] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3f1d920ce5]
[strallc:1047505] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3f1ecf12c3]
[strallc:1047505] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3f1ecfa7f9]
[strallc:1047505] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3f1ec9b628]
[strallc:1047505] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3f1ec9ec2d]
[strallc:1047505] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3f1ec9eea9]
[strallc:1047505] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3f24996d23]
[strallc:1047505] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3f2534048f]
[strallc:1047505] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3f2534fd75]
[strallc:1047505] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3f2e3b0da5]
[strallc:1047505] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3f2e3b1285]
[strallc:1047505] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55b4e494aca8]
[strallc:1047505] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3f25ab91cb]
[strallc:1047505] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3f25abf183]
[strallc:1047505] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3f25ac1093]
[strallc:1047505] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3f25ac1c57]
[strallc:1047505] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55b4e4941e1f]
[strallc:1047505] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3f24229d90]
[strallc:1047505] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3f24229e40]
[strallc:1047505] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55b4e4941f15]
[strallc:1047505] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 09 15:50 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

Running unit tests ...

[strallc:1047511] *** Process received signal ***
[strallc:1047511] Signal: Floating point exception (8)
[strallc:1047511] Signal code: Invalid floating point operation (7)
[strallc:1047511] Failing at address: 0x7f34bc948120
[strallc:1047511] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f34c3042520]
[strallc:1047511] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f34bc948120]
[strallc:1047511] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f34bc8c8c1a]
[strallc:1047511] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f34bc9683e3]
[strallc:1047511] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f34bc664a13]
[strallc:1047511] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f34bc720ce5]
[strallc:1047511] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f34bdaf12c3]
[strallc:1047511] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f34bdafa7f9]
[strallc:1047511] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f34bda9b628]
[strallc:1047511] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f34bda9ec2d]
[strallc:1047511] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f34bda9eea9]
[strallc:1047511] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f34c484ad23]
[strallc:1047511] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f34c48d048f]
[strallc:1047511] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f34c48dfd75]
[strallc:1047511] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f34cd399da5]
[strallc:1047511] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f34cd39a285]
[strallc:1047511] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x556a4f79080f]
[strallc:1047511] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f34c49e01cb]
[strallc:1047511] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f34c49e6183]
[strallc:1047511] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f34c49e8093]
[strallc:1047511] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f34c49e8c57]
[strallc:1047511] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x556a4f78cd5f]
[strallc:1047511] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f34c3029d90]
[strallc:1047511] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f34c3029e40]
[strallc:1047511] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x556a4f78ce55]
[strallc:1047511] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 09 15:50 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.01e-06)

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
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000087 s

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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000006 s

TachoSolver: Release
====================
[Passed] (0.00736 sec)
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
             time for numeric factorization:                    0.000005 s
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
[Passed] (0.00424 sec)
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
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000050 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000044 s
             total time spent:                                  0.000045 s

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000058 s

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
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000020 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000020 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000063 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000029 s
             total time spent:                                  0.000037 s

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
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000028 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001944e-01	Residual norm: 2.851426e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.266527e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000038 s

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
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000061 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852658e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.004078e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000020 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000044 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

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
             total time spent:                                  0.000031 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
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
             time for numeric factorization:                    0.000030 s
             total time spent:                                  0.000036 s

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
[Passed] (0.0266 sec)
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
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000004 s

TachoSolver: Release
====================
[Passed] (0.00391 sec)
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
[Passed] (0.00389 sec)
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
             time for numeric factorization:                    0.000026 s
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
             time for numeric solve:                            0.000006 s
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
             time for numeric solve:                            0.000006 s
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
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000006 s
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
             time for numeric factorization:                    0.000023 s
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
             total time spent:                                  0.000030 s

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
             time for numeric factorization:                    0.000031 s
             total time spent:                                  0.000038 s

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
             time for numeric solve:                            0.000006 s
             total time spent:                                  0.000007 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e+00	Residual norm: 2.852723e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.788085e-12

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
[Passed] (0.0193 sec)

Total Time: 0.0653 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.31 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 09 15:50 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.4e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (1.99e-05 sec)
[strallc:1047523] *** Process received signal ***
[strallc:1047523] Signal: Floating point exception (8)
[strallc:1047523] Signal code: Invalid floating point operation (7)
[strallc:1047523] Failing at address: 0x7f09eb148120
[strallc:1047523] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f09f1c42520]
[strallc:1047523] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f09eb148120]
[strallc:1047523] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f09eb0c8c1a]
[strallc:1047523] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f09eb1683e3]
[strallc:1047523] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f09eae64a13]
[strallc:1047523] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f09eaf20ce5]
[strallc:1047523] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f09eccf12c3]
[strallc:1047523] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f09eccfa7f9]
[strallc:1047523] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f09ecc9b628]
[strallc:1047523] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f09ecc9ec2d]
[strallc:1047523] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f09ecc9eea9]
[strallc:1047523] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f09f22afd23]
[strallc:1047523] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f09f2d7848f]
[strallc:1047523] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f09f2d87d75]
[strallc:1047523] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f09fb718da5]
[strallc:1047523] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f09fb719285]
[strallc:1047523] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5631829e65cb]
[strallc:1047523] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f09f2de01cb]
[strallc:1047523] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f09f2de6183]
[strallc:1047523] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f09f2de8093]
[strallc:1047523] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f09f2de8c57]
[strallc:1047523] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5631829d629f]
[strallc:1047523] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f09f1c29d90]
[strallc:1047523] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f09f1c29e40]
[strallc:1047523] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5631829d6395]
[strallc:1047523] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 09 15:50 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.21e-06)

Running unit tests ...

[strallc:1047529] *** Process received signal ***
[strallc:1047529] Signal: Floating point exception (8)
[strallc:1047529] Signal code: Invalid floating point operation (7)
[strallc:1047529] Failing at address: 0x7f35b2148120
[strallc:1047529] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f35b8c42520]
[strallc:1047529] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f35b2148120]
[strallc:1047529] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f35b20c8c1a]
[strallc:1047529] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f35b21683e3]
[strallc:1047529] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f35b1e64a13]
[strallc:1047529] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f35b1f20ce5]
[strallc:1047529] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f35b3cf12c3]
[strallc:1047529] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f35b3cfa7f9]
[strallc:1047529] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f35b3c9b628]
[strallc:1047529] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f35b3c9ec2d]
[strallc:1047529] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f35b3c9eea9]
[strallc:1047529] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f35b92afd23]
[strallc:1047529] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f35b9d5848f]
[strallc:1047529] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f35b9d67d75]
[strallc:1047529] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f35c26edda5]
[strallc:1047529] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f35c26ee285]
[strallc:1047529] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x56009491f828]
[strallc:1047529] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f35b9de01cb]
[strallc:1047529] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f35b9de6183]
[strallc:1047529] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f35b9de8093]
[strallc:1047529] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f35b9de8c57]
[strallc:1047529] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x560094901b2f]
[strallc:1047529] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f35b8c29d90]
[strallc:1047529] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f35b8c29e40]
[strallc:1047529] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x560094901c25]
[strallc:1047529] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 09 15:50 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.21e-06)

Running unit tests ...

[strallc:1047535] *** Process received signal ***
[strallc:1047535] Signal: Floating point exception (8)
[strallc:1047535] Signal code: Invalid floating point operation (7)
[strallc:1047535] Failing at address: 0x7f7d07748120
[strallc:1047535] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7d0de42520]
[strallc:1047535] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7d07748120]
[strallc:1047535] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f7d076c8c1a]
[strallc:1047535] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f7d077683e3]
[strallc:1047535] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7d07464a13]
[strallc:1047535] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7d07520ce5]
[strallc:1047535] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7d088f12c3]
[strallc:1047535] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7d088fa7f9]
[strallc:1047535] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7d0889b628]
[strallc:1047535] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7d0889ec2d]
[strallc:1047535] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7d0889eea9]
[strallc:1047535] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7d0ef8ad23]
[strallc:1047535] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7d0f61a48f]
[strallc:1047535] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7d0f629d75]
[strallc:1047535] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7d1813fda5]
[strallc:1047535] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7d18140285]
[strallc:1047535] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5639e306a033]
[strallc:1047535] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f7d17fe51cb]
[strallc:1047535] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f7d17feb183]
[strallc:1047535] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f7d17fed093]
[strallc:1047535] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f7d17fedc57]
[strallc:1047535] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5639e3061bef]
[strallc:1047535] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7d0de29d90]
[strallc:1047535] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7d0de29e40]
[strallc:1047535] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5639e3061ce5]
[strallc:1047535] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 09 15:50 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runTachoSolverUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.06e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.8906e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.608e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000017 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000062 s

ExternalInterface:: factorize time 7.7813e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000041 s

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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000185466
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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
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
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000167757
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

ExternalInterface:: analyze time 9.415e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 2.789e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000040 s

ExternalInterface:: factorize time 5.2756e-05
TachoSolver: Solve SymLU
========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000003 s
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

tacho:: solve time (10) = 0.000165973
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000007 s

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

tacho:: solve time (10) = 0.000148778
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00101 sec)

Total Time: 0.00109 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 09 15:50 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runMeshMapUnitTests" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.47e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0166 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.0069 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00284 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00116 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00537 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.68e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.9e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00348 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.0034 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00331 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/NT_Morph/analyze/src/Plato_MeshMap.hpp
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
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
        = rel_err(0.8, 0) = 1
          <= tol = 1e-12 : FAILED
 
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
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00353 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00128 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00362 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.21 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.09 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

Total Time: 8.39 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[33529,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.65 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 09 15:50 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 09 15:50 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (2.2e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.5e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (7e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.3e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (4e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (9e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (4e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (5e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (3e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.5e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000148 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.9e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (3.2e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (6e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (4.7e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (2.3e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (5.6e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.6e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2.4e-05 sec)

Total Time: 0.00081 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 09 15:50 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 09 15:50 MST
