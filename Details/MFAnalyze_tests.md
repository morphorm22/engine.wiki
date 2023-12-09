Start testing: Dec 08 23:05 MST
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoMathHelpersUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.11e-06)

Running unit tests ...

[strallc:1627534] *** Process received signal ***
[strallc:1627534] Signal: Floating point exception (8)
[strallc:1627534] Signal code: Invalid floating point operation (7)
[strallc:1627534] Failing at address: 0x7fc764948120
[strallc:1627534] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fc76b442520]
[strallc:1627534] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fc764948120]
[strallc:1627534] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fc7648c8c1a]
[strallc:1627534] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fc7649683e3]
[strallc:1627534] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fc764664a13]
[strallc:1627534] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fc764720ce5]
[strallc:1627534] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fc7664f12c3]
[strallc:1627534] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fc7664fa7f9]
[strallc:1627534] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fc76649b628]
[strallc:1627534] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fc76649ec2d]
[strallc:1627534] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fc76649eea9]
[strallc:1627534] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7fc76bb96d23]
[strallc:1627534] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fc76c52048f]
[strallc:1627534] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fc76c52fd75]
[strallc:1627534] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fc774f69da5]
[strallc:1627534] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fc774f6a285]
[strallc:1627534] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(+0x67796)[0x56128d925796]
[strallc:1627534] [17] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x56128d9271ad]
[strallc:1627534] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fc774e0f1cb]
[strallc:1627534] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fc774e15183]
[strallc:1627534] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fc774e17093]
[strallc:1627534] [21] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fc774e17c57]
[strallc:1627534] [22] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x56128d8fdb7f]
[strallc:1627534] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fc76b429d90]
[strallc:1627534] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fc76b429e40]
[strallc:1627534] [25] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x56128d8fdc75]
[strallc:1627534] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Dec 08 23:05 MST
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runBLASUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.06e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.6e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.26e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.43e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.24e-06 sec)
[strallc:1627540] *** Process received signal ***
[strallc:1627540] Signal: Floating point exception (8)
[strallc:1627540] Signal code: Invalid floating point operation (7)
[strallc:1627540] Failing at address: 0x7f38b2f48120
[strallc:1627540] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f38c2642520]
[strallc:1627540] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f38b2f48120]
[strallc:1627540] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f38b2ec8c1a]
[strallc:1627540] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f38b2f683e3]
[strallc:1627540] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f38b2c64a13]
[strallc:1627540] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f38b2d20ce5]
[strallc:1627540] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f38b3af12c3]
[strallc:1627540] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f38b3afa7f9]
[strallc:1627540] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f38b3a9b628]
[strallc:1627540] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f38b3a9ec2d]
[strallc:1627540] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f38b3a9eea9]
[strallc:1627540] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f38c2c70d23]
[strallc:1627540] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f38c31c648f]
[strallc:1627540] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f38c31d5d75]
[strallc:1627540] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f38c3a40da5]
[strallc:1627540] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f38c3a41285]
[strallc:1627540] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55a782647ca8]
[strallc:1627540] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f38c33e01cb]
[strallc:1627540] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f38c33e6183]
[strallc:1627540] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f38c33e8093]
[strallc:1627540] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f38c33e8c57]
[strallc:1627540] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests(main+0x4f)[0x55a7826459af]
[strallc:1627540] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f38c2629d90]
[strallc:1627540] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f38c2629e40]
[strallc:1627540] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BLASUnitTests(_start+0x25)[0x55a782645aa5]
[strallc:1627540] *** End of error message ***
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
"runBLASUnitTests" end time: Dec 08 23:05 MST
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElectroThermalUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.51e-06)

Running unit tests ...

[strallc:1627546] *** Process received signal ***
[strallc:1627546] Signal: Floating point exception (8)
[strallc:1627546] Signal code: Invalid floating point operation (7)
[strallc:1627546] Failing at address: 0x7f8efc548120
[strallc:1627546] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8f03042520]
[strallc:1627546] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8efc548120]
[strallc:1627546] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8efc4c8c1a]
[strallc:1627546] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8efc5683e3]
[strallc:1627546] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8efc264a13]
[strallc:1627546] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8efc320ce5]
[strallc:1627546] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8efe0f12c3]
[strallc:1627546] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8efe0fa7f9]
[strallc:1627546] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8efe09b628]
[strallc:1627546] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8efe09ec2d]
[strallc:1627546] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8efe09eea9]
[strallc:1627546] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8f03b96d23]
[strallc:1627546] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8f0411248f]
[strallc:1627546] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8f04121d75]
[strallc:1627546] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f8f0cc34da5]
[strallc:1627546] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f8f0cc35285]
[strallc:1627546] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x557bf12d2712]
[strallc:1627546] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f8f0cc011cb]
[strallc:1627546] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f8f0cc07183]
[strallc:1627546] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f8f0cc09093]
[strallc:1627546] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f8f0cc09c57]
[strallc:1627546] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x557bf12d044f]
[strallc:1627546] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8f03029d90]
[strallc:1627546] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8f03029e40]
[strallc:1627546] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x557bf12d0545]
[strallc:1627546] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Dec 08 23:05 MST
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runEllipticNitscheUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.68e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000264 sec)
[strallc:1627552] *** Process received signal ***
[strallc:1627552] Signal: Floating point exception (8)
[strallc:1627552] Signal code: Invalid floating point operation (7)
[strallc:1627552] Failing at address: 0x7f9002b48120
[strallc:1627552] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9009642520]
[strallc:1627552] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9002b48120]
[strallc:1627552] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9002ac8c1a]
[strallc:1627552] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9002b683e3]
[strallc:1627552] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9002864a13]
[strallc:1627552] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9002920ce5]
[strallc:1627552] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f90046f12c3]
[strallc:1627552] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f90046fa7f9]
[strallc:1627552] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f900469b628]
[strallc:1627552] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f900469ec2d]
[strallc:1627552] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f900469eea9]
[strallc:1627552] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9009d96d23]
[strallc:1627552] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f900a76a48f]
[strallc:1627552] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f900a779d75]
[strallc:1627552] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f90131a2da5]
[strallc:1627552] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f90131a3285]
[strallc:1627552] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5629750d1d6e]
[strallc:1627552] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f900a8b91cb]
[strallc:1627552] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f900a8bf183]
[strallc:1627552] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f900a8c1093]
[strallc:1627552] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f900a8c1c57]
[strallc:1627552] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5629750cd8df]
[strallc:1627552] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9009629d90]
[strallc:1627552] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9009629e40]
[strallc:1627552] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5629750cd9d5]
[strallc:1627552] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Dec 08 23:05 MST
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runLinearMaterialModelUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.65e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000138 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (0.000106 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.49e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.02e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.07e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.85e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.9e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (2.98e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (2.98e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (2.88e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.12e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000145 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.47e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.04e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.76e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (4.96e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (4.93e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.61e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.02e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.57e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.52e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.43e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.43e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (6.34e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.39e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.45e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.41e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.4e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.4e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.42e-05 sec)

Total Time: 0.00181 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Dec 08 23:05 MST
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoMaterialModelUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.01e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000269 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.95e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000239 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00186 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000201 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00174 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000142 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000352 sec)

Total Time: 0.00502 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Dec 08 23:05 MST
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MaterialBasisUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runMaterialBasisUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.16e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000336 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (9.88e-05 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (8.97e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000296 sec)

Total Time: 0.000936 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Dec 08 23:05 MST
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runReadDataUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.29e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.57e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.36e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.09e-05 sec)
[strallc:1627576] *** Process received signal ***
[strallc:1627576] Signal: Floating point exception (8)
[strallc:1627576] Signal code: Invalid floating point operation (7)
[strallc:1627576] Failing at address: 0x7ff5d4348120
[strallc:1627576] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ff5dae42520]
[strallc:1627576] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ff5d4348120]
[strallc:1627576] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ff5d42c8c1a]
[strallc:1627576] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ff5d43683e3]
[strallc:1627576] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ff5d4064a13]
[strallc:1627576] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ff5d4120ce5]
[strallc:1627576] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ff5d5ef12c3]
[strallc:1627576] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ff5d5efa7f9]
[strallc:1627576] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ff5d5e9b628]
[strallc:1627576] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ff5d5e9ec2d]
[strallc:1627576] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7ff5d5e9eea9]
[strallc:1627576] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7ff5db996d23]
[strallc:1627576] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ff5e47ca48f]
[strallc:1627576] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ff5e47d9d75]
[strallc:1627576] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ff5e4951da5]
[strallc:1627576] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ff5e4952285]
[strallc:1627576] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x55de57742927]
[strallc:1627576] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ff5e491e1cb]
[strallc:1627576] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ff5e4924183]
[strallc:1627576] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ff5e4926093]
[strallc:1627576] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ff5e4926c57]
[strallc:1627576] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests(main+0x4f)[0x55de5773e57f]
[strallc:1627576] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ff5dae29d90]
[strallc:1627576] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ff5dae29e40]
[strallc:1627576] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ReadDataUnitTests(_start+0x25)[0x55de5773e675]
[strallc:1627576] *** End of error message ***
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
"runReadDataUnitTests" end time: Dec 08 23:05 MST
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoSpatialModelUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.15e-06)

Running unit tests ...

[strallc:1627582] *** Process received signal ***
[strallc:1627582] Signal: Floating point exception (8)
[strallc:1627582] Signal code: Invalid floating point operation (7)
[strallc:1627582] Failing at address: 0x7f49ad748120
[strallc:1627582] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f49b4242520]
[strallc:1627582] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f49ad748120]
[strallc:1627582] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f49ad6c8c1a]
[strallc:1627582] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f49ad7683e3]
[strallc:1627582] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f49ad464a13]
[strallc:1627582] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f49ad520ce5]
[strallc:1627582] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f49af2f12c3]
[strallc:1627582] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f49af2fa7f9]
[strallc:1627582] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f49af29b628]
[strallc:1627582] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f49af29ec2d]
[strallc:1627582] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f49af29eea9]
[strallc:1627582] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f49b5334d23]
[strallc:1627582] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f49b53a948f]
[strallc:1627582] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f49b53b8d75]
[strallc:1627582] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f49bddf9da5]
[strallc:1627582] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f49bddfa285]
[strallc:1627582] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x142)[0x557a15aceb82]
[strallc:1627582] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f49b54b91cb]
[strallc:1627582] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f49b54bf183]
[strallc:1627582] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f49b54c1093]
[strallc:1627582] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f49b54c1c57]
[strallc:1627582] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x557a15acc3df]
[strallc:1627582] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f49b4229d90]
[strallc:1627582] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f49b4229e40]
[strallc:1627582] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x557a15acc4d5]
[strallc:1627582] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Dec 08 23:05 MST
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElementUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.31e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.54e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.98e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.76e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.35e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.25e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.63e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.83e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.04e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.21e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.47e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.77e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.58e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.85e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000181 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000188 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.46e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.17e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.01e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.69e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.77e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000136 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (6.65e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.38e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.71e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.59e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (2.36e-05 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.23e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.95e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.05e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.08e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.68e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.39e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.43e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.02e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.46e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.58e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.18e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.14e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.44e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.09e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.56e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.71e-05 sec)
[strallc:1627588] *** Process received signal ***
[strallc:1627588] Signal: Floating point exception (8)
[strallc:1627588] Signal code: Invalid floating point operation (7)
[strallc:1627588] Failing at address: 0x7f6dec548120
[strallc:1627588] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6dfbe42520]
[strallc:1627588] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6dec548120]
[strallc:1627588] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6dec4c8c1a]
[strallc:1627588] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6dec5683e3]
[strallc:1627588] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6dec264a13]
[strallc:1627588] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6dec320ce5]
[strallc:1627588] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6dedcf12c3]
[strallc:1627588] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6dedcfa7f9]
[strallc:1627588] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6dedc9b628]
[strallc:1627588] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6dedc9ec2d]
[strallc:1627588] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6dedc9eea9]
[strallc:1627588] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6dfc092d23]
[strallc:1627588] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6dfc5c848f]
[strallc:1627588] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6dfc5d7d75]
[strallc:1627588] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6dfcc8eda5]
[strallc:1627588] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6dfcc8f285]
[strallc:1627588] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561a9bac09a8]
[strallc:1627588] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6dfcb361cb]
[strallc:1627588] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6dfcb3c183]
[strallc:1627588] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6dfcb3e093]
[strallc:1627588] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6dfcb3ec57]
[strallc:1627588] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests(main+0x4f)[0x561a9ba96e9f]
[strallc:1627588] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6dfbe29d90]
[strallc:1627588] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6dfbe29e40]
[strallc:1627588] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElementUnitTests(_start+0x25)[0x561a9ba96f95]
[strallc:1627588] *** End of error message ***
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
"runElementUnitTests" end time: Dec 08 23:05 MST
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runPlatoMathTypesUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.45e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000345 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (8.37e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (3.25e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (8.57e-06 sec)

Total Time: 0.00057 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Dec 08 23:05 MST
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/TensorNormUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runTensorNormUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.34e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000245 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (7.94e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.04e-05 sec)

Total Time: 0.00048 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.18 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Dec 08 23:05 MST
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.96e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.93e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.18e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.35e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.34e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.82e-06 sec)

Total Time: 0.000118 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Dec 08 23:05 MST
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runThermostaticUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.53e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000164 sec)
[strallc:1627612] *** Process received signal ***
[strallc:1627612] Signal: Floating point exception (8)
[strallc:1627612] Signal code: Invalid floating point operation (7)
[strallc:1627612] Failing at address: 0x7f815f148120
[strallc:1627612] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f8165c42520]
[strallc:1627612] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f815f148120]
[strallc:1627612] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f815f0c8c1a]
[strallc:1627612] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f815f1683e3]
[strallc:1627612] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f815ee64a13]
[strallc:1627612] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f815ef20ce5]
[strallc:1627612] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f8160cf12c3]
[strallc:1627612] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f8160cfa7f9]
[strallc:1627612] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f8160c9b628]
[strallc:1627612] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f8160c9ec2d]
[strallc:1627612] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f8160c9eea9]
[strallc:1627612] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f8166396d23]
[strallc:1627612] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f8166d2048f]
[strallc:1627612] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f8166d2fd75]
[strallc:1627612] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f816f76cda5]
[strallc:1627612] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f816f76d285]
[strallc:1627612] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c6e30acc68]
[strallc:1627612] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f816f6121cb]
[strallc:1627612] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f816f618183]
[strallc:1627612] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f816f61a093]
[strallc:1627612] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f816f61ac57]
[strallc:1627612] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests(main+0x4f)[0x55c6e309c22f]
[strallc:1627612] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f8165c29d90]
[strallc:1627612] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f8165c29e40]
[strallc:1627612] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermostaticUnitTests(_start+0x25)[0x55c6e309c325]
[strallc:1627612] *** End of error message ***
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
"runThermostaticUnitTests" end time: Dec 08 23:05 MST
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElastostaticUnitTests" start time: Dec 08 23:05 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.39e-06)

Running unit tests ...

[strallc:1627618] *** Process received signal ***
[strallc:1627618] Signal: Floating point exception (8)
[strallc:1627618] Signal code: Invalid floating point operation (7)
[strallc:1627618] Failing at address: 0x7fcc69d48120
[strallc:1627618] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fcc70842520]
[strallc:1627618] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fcc69d48120]
[strallc:1627618] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fcc69cc8c1a]
[strallc:1627618] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fcc69d683e3]
[strallc:1627618] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fcc69a64a13]
[strallc:1627618] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fcc69b20ce5]
[strallc:1627618] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fcc6b8f12c3]
[strallc:1627618] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fcc6b8fa7f9]
[strallc:1627618] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fcc6b89b628]
[strallc:1627618] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fcc6b89ec2d]
[strallc:1627618] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fcc6b89eea9]
[strallc:1627618] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7fcc70f96d23]
[strallc:1627618] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fcc7190148f]
[strallc:1627618] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fcc71910d75]
[strallc:1627618] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fcc7a34bda5]
[strallc:1627618] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fcc7a34c285]
[strallc:1627618] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55757b091323]
[strallc:1627618] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fcc7a1f11cb]
[strallc:1627618] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fcc7a1f7183]
[strallc:1627618] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fcc7a1f9093]
[strallc:1627618] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fcc7a1f9c57]
[strallc:1627618] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55757b08111f]
[strallc:1627618] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fcc70829d90]
[strallc:1627618] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fcc70829e40]
[strallc:1627618] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55757b081215]
[strallc:1627618] *** End of error message ***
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
"runElastostaticUnitTests" end time: Dec 08 23:06 MST
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElastic_Tet10UnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.41e-06)

Running unit tests ...

[strallc:1627624] *** Process received signal ***
[strallc:1627624] Signal: Floating point exception (8)
[strallc:1627624] Signal code: Invalid floating point operation (7)
[strallc:1627624] Failing at address: 0x7febedf48120
[strallc:1627624] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7febf4a42520]
[strallc:1627624] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7febedf48120]
[strallc:1627624] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7febedec8c1a]
[strallc:1627624] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7febedf683e3]
[strallc:1627624] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7febedc64a13]
[strallc:1627624] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7febedd20ce5]
[strallc:1627624] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7febefaf12c3]
[strallc:1627624] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7febefafa7f9]
[strallc:1627624] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7febefa9b628]
[strallc:1627624] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7febefa9ec2d]
[strallc:1627624] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7febefa9eea9]
[strallc:1627624] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7febf5596d23]
[strallc:1627624] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7febfe59c48f]
[strallc:1627624] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7febfe5abd75]
[strallc:1627624] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7febfe67bda5]
[strallc:1627624] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7febfe67c285]
[strallc:1627624] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x5572e4602273]
[strallc:1627624] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7febfe6481cb]
[strallc:1627624] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7febfe64e183]
[strallc:1627624] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7febfe650093]
[strallc:1627624] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7febfe650c57]
[strallc:1627624] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x5572e45ed95f]
[strallc:1627624] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7febf4a29d90]
[strallc:1627624] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7febf4a29e40]
[strallc:1627624] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x5572e45eda55]
[strallc:1627624] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Dec 08 23:06 MST
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runThermoelasticUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

[strallc:1627630] *** Process received signal ***
[strallc:1627630] Signal: Floating point exception (8)
[strallc:1627630] Signal code: Invalid floating point operation (7)
[strallc:1627630] Failing at address: 0x7fdfa0f48120
[strallc:1627630] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fdfa7a42520]
[strallc:1627630] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fdfa0f48120]
[strallc:1627630] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fdfa0ec8c1a]
[strallc:1627630] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fdfa0f683e3]
[strallc:1627630] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fdfa0c64a13]
[strallc:1627630] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fdfa0d20ce5]
[strallc:1627630] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fdfa2af12c3]
[strallc:1627630] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fdfa2afa7f9]
[strallc:1627630] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fdfa2a9b628]
[strallc:1627630] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fdfa2a9ec2d]
[strallc:1627630] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fdfa2a9eea9]
[strallc:1627630] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7fdfa8596d23]
[strallc:1627630] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fdfa8b3248f]
[strallc:1627630] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fdfa8b41d75]
[strallc:1627630] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fdfb164f540]
[strallc:1627630] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x559a84125c89]
[strallc:1627630] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fdfb161e1cb]
[strallc:1627630] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fdfb1624183]
[strallc:1627630] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fdfb1626093]
[strallc:1627630] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fdfb1626c57]
[strallc:1627630] [20] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x559a8412290f]
[strallc:1627630] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fdfa7a29d90]
[strallc:1627630] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fdfa7a29e40]
[strallc:1627630] [23] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x559a84122a05]
[strallc:1627630] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Dec 08 23:06 MST
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runAugLagStressUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.31e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.09e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.7e-05 sec)
[strallc:1627636] *** Process received signal ***
[strallc:1627636] Signal: Floating point exception (8)
[strallc:1627636] Signal code: Invalid floating point operation (7)
[strallc:1627636] Failing at address: 0x7f1f4fd48120
[strallc:1627636] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1f56442520]
[strallc:1627636] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1f4fd48120]
[strallc:1627636] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1f4fcc8c1a]
[strallc:1627636] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1f4fd683e3]
[strallc:1627636] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1f4fa64a13]
[strallc:1627636] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1f4fb20ce5]
[strallc:1627636] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1f50ef12c3]
[strallc:1627636] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1f50efa7f9]
[strallc:1627636] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1f50e9b628]
[strallc:1627636] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1f50e9ec2d]
[strallc:1627636] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1f50e9eea9]
[strallc:1627636] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1f56b96d23]
[strallc:1627636] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1f5754048f]
[strallc:1627636] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1f5754fd75]
[strallc:1627636] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1f605b9da5]
[strallc:1627636] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1f605ba285]
[strallc:1627636] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55f422409138]
[strallc:1627636] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1f57cb91cb]
[strallc:1627636] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1f57cbf183]
[strallc:1627636] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1f57cc1093]
[strallc:1627636] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1f57cc1c57]
[strallc:1627636] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55f4223ff79f]
[strallc:1627636] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1f56429d90]
[strallc:1627636] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1f56429e40]
[strallc:1627636] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55f4223ff895]
[strallc:1627636] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Dec 08 23:06 MST
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElectrostaticsUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.66e-06)

Running unit tests ...

[strallc:1627642] *** Process received signal ***
[strallc:1627642] Signal: Floating point exception (8)
[strallc:1627642] Signal code: Invalid floating point operation (7)
[strallc:1627642] Failing at address: 0x7f82d0f48120
[strallc:1627642] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f82d7a42520]
[strallc:1627642] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f82d0f48120]
[strallc:1627642] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f82d0ec8c1a]
[strallc:1627642] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f82d0f683e3]
[strallc:1627642] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f82d0c64a13]
[strallc:1627642] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f82d0d20ce5]
[strallc:1627642] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f82d2af12c3]
[strallc:1627642] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f82d2afa7f9]
[strallc:1627642] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f82d2a9b628]
[strallc:1627642] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f82d2a9ec2d]
[strallc:1627642] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f82d2a9eea9]
[strallc:1627642] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f82d80afd23]
[strallc:1627642] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f82d8b5848f]
[strallc:1627642] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f82d8b67d75]
[strallc:1627642] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f82e1501da5]
[strallc:1627642] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f82e1502285]
[strallc:1627642] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5574c061b748]
[strallc:1627642] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f82d8be01cb]
[strallc:1627642] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f82d8be6183]
[strallc:1627642] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f82d8be8093]
[strallc:1627642] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f82d8be8c57]
[strallc:1627642] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x5574c061690f]
[strallc:1627642] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f82d7a29d90]
[strallc:1627642] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f82d7a29e40]
[strallc:1627642] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x5574c0616a05]
[strallc:1627642] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Dec 08 23:06 MST
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElectroelasticUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.08e-06)

Running unit tests ...

[strallc:1627648] *** Process received signal ***
[strallc:1627648] Signal: Floating point exception (8)
[strallc:1627648] Signal code: Invalid floating point operation (7)
[strallc:1627648] Failing at address: 0x7f0b44f48120
[strallc:1627648] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0b4ba42520]
[strallc:1627648] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0b44f48120]
[strallc:1627648] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0b44ec8c1a]
[strallc:1627648] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0b44f683e3]
[strallc:1627648] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0b44c64a13]
[strallc:1627648] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0b44d20ce5]
[strallc:1627648] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0b46af12c3]
[strallc:1627648] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0b46afa7f9]
[strallc:1627648] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0b46a9b628]
[strallc:1627648] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0b46a9ec2d]
[strallc:1627648] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0b46a9eea9]
[strallc:1627648] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0b4c196d23]
[strallc:1627648] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0b4cb4048f]
[strallc:1627648] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0b4cb4fd75]
[strallc:1627648] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0b55588da5]
[strallc:1627648] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0b55589285]
[strallc:1627648] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55ed9d982ed3]
[strallc:1627648] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0b5542e1cb]
[strallc:1627648] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0b55434183]
[strallc:1627648] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0b55436093]
[strallc:1627648] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0b55436c57]
[strallc:1627648] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55ed9d980f5f]
[strallc:1627648] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0b4ba29d90]
[strallc:1627648] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0b4ba29e40]
[strallc:1627648] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55ed9d981055]
[strallc:1627648] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Dec 08 23:06 MST
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runSolutionFunctionUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.66e-06)

Running unit tests ...

[strallc:1627654] *** Process received signal ***
[strallc:1627654] Signal: Floating point exception (8)
[strallc:1627654] Signal code: Invalid floating point operation (7)
[strallc:1627654] Failing at address: 0x7f1416f48120
[strallc:1627654] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f141da42520]
[strallc:1627654] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1416f48120]
[strallc:1627654] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1416ec8c1a]
[strallc:1627654] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1416f683e3]
[strallc:1627654] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1416c64a13]
[strallc:1627654] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1416d20ce5]
[strallc:1627654] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1418af12c3]
[strallc:1627654] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1418afa7f9]
[strallc:1627654] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1418a9b628]
[strallc:1627654] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1418a9ec2d]
[strallc:1627654] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1418a9eea9]
[strallc:1627654] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f141e0afd23]
[strallc:1627654] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f141eb5848f]
[strallc:1627654] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f141eb67d75]
[strallc:1627654] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f1427501540]
[strallc:1627654] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55f4d9a7b562]
[strallc:1627654] [16] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f141ebe01cb]
[strallc:1627654] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f141ebe6183]
[strallc:1627654] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f141ebe8093]
[strallc:1627654] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f141ebe8c57]
[strallc:1627654] [20] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55f4d9a7984f]
[strallc:1627654] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f141da29d90]
[strallc:1627654] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f141da29e40]
[strallc:1627654] [23] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55f4d9a79945]
[strallc:1627654] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Dec 08 23:06 MST
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runSolverInterfaceUnitTests" start time: Dec 08 23:06 MST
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
             time for copying A into supernodes:                0.000025 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000004 s
             time for numeric solve:                            0.000033 s
             total time spent:                                  0.000038 s

TachoSolver: Release
====================
[Passed] (0.000548 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000161 sec)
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
[Passed] (0.000141 sec)
[strallc:1627660] *** Process received signal ***
[strallc:1627660] Signal: Floating point exception (8)
[strallc:1627660] Signal code: Invalid floating point operation (7)
[strallc:1627660] Failing at address: 0x7f64d3f48120
[strallc:1627660] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f64da242520]
[strallc:1627660] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f64d3f48120]
[strallc:1627660] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f64d3ec8c1a]
[strallc:1627660] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f64d3f683e3]
[strallc:1627660] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f64d3c64a13]
[strallc:1627660] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f64d3d20ce5]
[strallc:1627660] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f64d50f12c3]
[strallc:1627660] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f64d50fa7f9]
[strallc:1627660] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f64d509b628]
[strallc:1627660] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f64d509ec2d]
[strallc:1627660] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f64d509eea9]
[strallc:1627660] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f64da996d23]
[strallc:1627660] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f64dc05048f]
[strallc:1627660] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f64dc05fd75]
[strallc:1627660] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f64e49f2da5]
[strallc:1627660] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f64e49f3285]
[strallc:1627660] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5633a0e9db56]
[strallc:1627660] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f64db42a1cb]
[strallc:1627660] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f64db430183]
[strallc:1627660] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f64db432093]
[strallc:1627660] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f64db432c57]
[strallc:1627660] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5633a0e8ffff]
[strallc:1627660] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f64da229d90]
[strallc:1627660] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f64da229e40]
[strallc:1627660] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5633a0e900f5]
[strallc:1627660] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Dec 08 23:06 MST
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runAugLagStressCriterionUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.97e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000196 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.18e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.00011 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.11e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.38e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.06e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (1.94e-05 sec)
[strallc:1627666] *** Process received signal ***
[strallc:1627666] Signal: Floating point exception (8)
[strallc:1627666] Signal code: Invalid floating point operation (7)
[strallc:1627666] Failing at address: 0x7f2280948120
[strallc:1627666] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2287042520]
[strallc:1627666] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f2280948120]
[strallc:1627666] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f22808c8c1a]
[strallc:1627666] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f22809683e3]
[strallc:1627666] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f2280664a13]
[strallc:1627666] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f2280720ce5]
[strallc:1627666] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f2281af12c3]
[strallc:1627666] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f2281afa7f9]
[strallc:1627666] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f2281a9b628]
[strallc:1627666] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f2281a9ec2d]
[strallc:1627666] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f2281a9eea9]
[strallc:1627666] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2287b96d23]
[strallc:1627666] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f228810148f]
[strallc:1627666] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f2288110d75]
[strallc:1627666] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f2291246da5]
[strallc:1627666] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f2291247285]
[strallc:1627666] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x556a2c3c3ca8]
[strallc:1627666] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f22912131cb]
[strallc:1627666] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f2291219183]
[strallc:1627666] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f229121b093]
[strallc:1627666] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f229121bc57]
[strallc:1627666] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x556a2c3bae1f]
[strallc:1627666] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2287029d90]
[strallc:1627666] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2287029e40]
[strallc:1627666] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x556a2c3baf15]
[strallc:1627666] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Dec 08 23:06 MST
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runMultipointConstraintUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.42e-06)

Running unit tests ...

[strallc:1627672] *** Process received signal ***
[strallc:1627672] Signal: Floating point exception (8)
[strallc:1627672] Signal code: Invalid floating point operation (7)
[strallc:1627672] Failing at address: 0x7f1c1a748120
[strallc:1627672] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1c20e42520]
[strallc:1627672] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1c1a748120]
[strallc:1627672] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1c1a6c8c1a]
[strallc:1627672] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1c1a7683e3]
[strallc:1627672] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1c1a464a13]
[strallc:1627672] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1c1a520ce5]
[strallc:1627672] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1c1b8f12c3]
[strallc:1627672] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1c1b8fa7f9]
[strallc:1627672] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1c1b89b628]
[strallc:1627672] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1c1b89ec2d]
[strallc:1627672] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1c1b89eea9]
[strallc:1627672] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1c21596d23]
[strallc:1627672] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1c2265148f]
[strallc:1627672] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1c22660d75]
[strallc:1627672] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1c2b070da5]
[strallc:1627672] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1c2b071285]
[strallc:1627672] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x5640d7c6a80f]
[strallc:1627672] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1c226b91cb]
[strallc:1627672] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1c226bf183]
[strallc:1627672] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1c226c1093]
[strallc:1627672] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1c226c1c57]
[strallc:1627672] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x5640d7c66d5f]
[strallc:1627672] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1c20e29d90]
[strallc:1627672] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1c20e29e40]
[strallc:1627672] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x5640d7c66e55]
[strallc:1627672] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Dec 08 23:06 MST
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.93e-06)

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
             time for copying A into supernodes:                0.000036 s
             time for numeric factorization:                    0.000043 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000035 s
             total time spent:                                  0.000040 s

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
[Passed] (0.00759 sec)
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
             total time spent:                                  0.000009 s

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
[Passed] (0.0041 sec)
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
             time for numeric factorization:                    0.000100 s
             total time spent:                                  0.000115 s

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
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000083 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000015 s
             total time spent:                                  0.000017 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000071 s
             total time spent:                                  0.000085 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.790717e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002407e-01	Residual norm: 2.788399e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.970962e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.430269e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000014 s
             time for numeric factorization:                    0.000064 s
             total time spent:                                  0.000078 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000013 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002887e-01	Residual norm: 2.725061e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.546690e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000065 s
             total time spent:                                  0.000079 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000002 s
             time for numeric solve:                            0.000014 s
             total time spent:                                  0.000015 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000051 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000055 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 1.542111e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000036 s
             total time spent:                                  0.000046 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.397909e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000045 s
             total time spent:                                  0.000054 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e-01	Residual norm: 2.852074e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.453148e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000010 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e-01	Residual norm: 2.854019e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.423214e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000034 s
             total time spent:                                  0.000043 s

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
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000054 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000011 s
             total time spent:                                  0.000012 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852787e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.405582e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000009 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000044 s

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
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000046 s
             total time spent:                                  0.000056 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000010 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001934e-01	Residual norm: 2.852852e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.663259e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000010 s
             time for numeric factorization:                    0.000035 s
             total time spent:                                  0.000045 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.766627e-13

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
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000009 s
             total time spent:                                  0.000011 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.909052e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000041 s
             total time spent:                                  0.000049 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000017 s
             total time spent:                                  0.000018 s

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
             time for numeric factorization:                    0.000033 s
             total time spent:                                  0.000040 s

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
[Passed] (0.041 sec)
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
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

TachoSolver: Release
====================
[Passed] (0.00448 sec)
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
[Passed] (0.00417 sec)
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
             total time spent:                                  0.000034 s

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
             time for copying A into supernodes:                0.000008 s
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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000032 s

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
             total time spent:                                  0.000032 s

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
             time for copying A into supernodes:                0.000008 s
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
             total time spent:                                  0.000008 s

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
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000030 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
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
[Passed] (0.02 sec)

Total Time: 0.0815 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.33 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Dec 08 23:06 MST
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.03e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.63e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.02e-05 sec)
[strallc:1627684] *** Process received signal ***
[strallc:1627684] Signal: Floating point exception (8)
[strallc:1627684] Signal code: Invalid floating point operation (7)
[strallc:1627684] Failing at address: 0x7fa2e3d48120
[strallc:1627684] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fa2ea842520]
[strallc:1627684] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fa2e3d48120]
[strallc:1627684] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fa2e3cc8c1a]
[strallc:1627684] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fa2e3d683e3]
[strallc:1627684] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fa2e3a64a13]
[strallc:1627684] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fa2e3b20ce5]
[strallc:1627684] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fa2e58f12c3]
[strallc:1627684] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fa2e58fa7f9]
[strallc:1627684] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fa2e589b628]
[strallc:1627684] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fa2e589ec2d]
[strallc:1627684] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7fa2e589eea9]
[strallc:1627684] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7fa2eaeafd23]
[strallc:1627684] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fa2eb95848f]
[strallc:1627684] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fa2eb967d75]
[strallc:1627684] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fa2f42fdda5]
[strallc:1627684] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fa2f42fe285]
[strallc:1627684] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5585c30c95cb]
[strallc:1627684] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fa2eb9e01cb]
[strallc:1627684] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fa2eb9e6183]
[strallc:1627684] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fa2eb9e8093]
[strallc:1627684] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fa2eb9e8c57]
[strallc:1627684] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5585c30b929f]
[strallc:1627684] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fa2ea829d90]
[strallc:1627684] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fa2ea829e40]
[strallc:1627684] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5585c30b9395]
[strallc:1627684] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Dec 08 23:06 MST
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.07e-06)

Running unit tests ...

[strallc:1627690] *** Process received signal ***
[strallc:1627690] Signal: Floating point exception (8)
[strallc:1627690] Signal code: Invalid floating point operation (7)
[strallc:1627690] Failing at address: 0x7f46fd948120
[strallc:1627690] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f4704442520]
[strallc:1627690] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f46fd948120]
[strallc:1627690] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f46fd8c8c1a]
[strallc:1627690] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f46fd9683e3]
[strallc:1627690] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f46fd664a13]
[strallc:1627690] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f46fd720ce5]
[strallc:1627690] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f46ff4f12c3]
[strallc:1627690] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f46ff4fa7f9]
[strallc:1627690] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f46ff49b628]
[strallc:1627690] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f46ff49ec2d]
[strallc:1627690] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f46ff49eea9]
[strallc:1627690] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4704b96d23]
[strallc:1627690] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f470554048f]
[strallc:1627690] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f470554fd75]
[strallc:1627690] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f470df83da5]
[strallc:1627690] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f470df84285]
[strallc:1627690] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55dca6321828]
[strallc:1627690] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f470de291cb]
[strallc:1627690] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f470de2f183]
[strallc:1627690] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f470de31093]
[strallc:1627690] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f470de31c57]
[strallc:1627690] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55dca6303b2f]
[strallc:1627690] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f4704429d90]
[strallc:1627690] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f4704429e40]
[strallc:1627690] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55dca6303c25]
[strallc:1627690] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Dec 08 23:06 MST
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runHelmholtzFilterUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.35e-06)

Running unit tests ...

[strallc:1627696] *** Process received signal ***
[strallc:1627696] Signal: Floating point exception (8)
[strallc:1627696] Signal code: Invalid floating point operation (7)
[strallc:1627696] Failing at address: 0x7f5690548120
[strallc:1627696] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5696c42520]
[strallc:1627696] [ 1] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5690548120]
[strallc:1627696] [ 2] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f56904c8c1a]
[strallc:1627696] [ 3] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f56905683e3]
[strallc:1627696] [ 4] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5690264a13]
[strallc:1627696] [ 5] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-ieobc3beae5kqoe7qkh6v43u667tfucv/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5690320ce5]
[strallc:1627696] [ 6] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f56916f12c3]
[strallc:1627696] [ 7] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f56916fa7f9]
[strallc:1627696] [ 8] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f569169b628]
[strallc:1627696] [ 9] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f569169ec2d]
[strallc:1627696] [10] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-kidjm3njia5h2hvd2ldbwues2xpmu66n/lib/libnetcdf.so.19(nc__create+0x19)[0x7f569169eea9]
[strallc:1627696] [11] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5697796d23]
[strallc:1627696] [12] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f569849148f]
[strallc:1627696] [13] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f56984a0d75]
[strallc:1627696] [14] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f56a0edfda5]
[strallc:1627696] [15] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f56a0ee0285]
[strallc:1627696] [16] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x5573b0b8b033]
[strallc:1627696] [17] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f56985e01cb]
[strallc:1627696] [18] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f56985e6183]
[strallc:1627696] [19] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f56985e8093]
[strallc:1627696] [20] /projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-amxjftmvvsdzsssxjdh2hcoi4g7qdggl/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f56985e8c57]
[strallc:1627696] [21] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x5573b0b82bef]
[strallc:1627696] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5696c29d90]
[strallc:1627696] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5696c29e40]
[strallc:1627696] [24] /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x5573b0b82ce5]
[strallc:1627696] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Dec 08 23:06 MST
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/TachoSolverUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runTachoSolverUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.23e-06)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 3.0522e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 7.313e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000018 s
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000066 s

ExternalInterface:: factorize time 8.4427e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000006 s
             time for numeric solve:                            0.000037 s
             total time spent:                                  0.000043 s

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

tacho:: solve time (10) = 0.000213443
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

tacho:: solve time (10) = 0.000169577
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

ExternalInterface:: analyze time 9.522e-06
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.336e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000038 s

ExternalInterface:: factorize time 5.0211e-05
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

tacho:: solve time (10) = 0.000171533
tacho:: relative error = 3.03478e-16
tacho PASS 
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000006 s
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

tacho:: solve time (10) = 0.000164677
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00107 sec)

Total Time: 0.00115 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Dec 08 23:06 MST
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/NT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-u6kj2y3lrlk2depdnvwovq5m5acckqau/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/MeshMapUnitTests"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests
"runMeshMapUnitTests" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.02e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0138 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.006 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00287 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00114 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00533 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.56e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.86e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00343 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00338 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00321 sec)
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
 [FAILED]  (0.00123 sec) PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00365 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00352 sec)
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
 [FAILED]  (0.00125 sec) PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest
 Location: /projects/NT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:1237
 
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00373 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.08 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 
    13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... 

Total Time: 8.37 sec

Summary: total = 17, run = 17, passed = 15, failed = 2

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[44847,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.63 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Dec 08 23:06 MST
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/NT_Morph/analyze/spack-build-qe3e6rw/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Dec 08 23:06 MST
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 7e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.8e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1.1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (5e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.2e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (5e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (4e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.3e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000116 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.2e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.5e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.7e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.8e-05 sec)

Total Time: 0.000646 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Dec 08 23:06 MST
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Dec 08 23:06 MST
