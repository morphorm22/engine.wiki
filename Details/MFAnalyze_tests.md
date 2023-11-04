Start testing: Nov 04 04:58 MDT
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runPlatoMathHelpersUnitTests" start time: Nov 04 04:58 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.66e-06)

Running unit tests ...

[strallc:1292634] *** Process received signal ***
[strallc:1292634] Signal: Floating point exception (8)
[strallc:1292634] Signal code: Invalid floating point operation (7)
[strallc:1292634] Failing at address: 0x7f7405548120
[strallc:1292634] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f740c042520]
[strallc:1292634] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7405548120]
[strallc:1292634] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f74054c8c1a]
[strallc:1292634] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f74055683e3]
[strallc:1292634] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7405264a13]
[strallc:1292634] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7405320ce5]
[strallc:1292634] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f74070f12c3]
[strallc:1292634] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f74070fa7f9]
[strallc:1292634] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f740709b628]
[strallc:1292634] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f740709ec2d]
[strallc:1292634] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f740709eea9]
[strallc:1292634] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f740c6afd23]
[strallc:1292634] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f740d17848f]
[strallc:1292634] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f740d187d75]
[strallc:1292634] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7415a10da5]
[strallc:1292634] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7415a11285]
[strallc:1292634] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoMathHelpersUnitTests(+0x675f6)[0x562f880d55f6]
[strallc:1292634] [17] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x562f880d700d]
[strallc:1292634] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f740d1e01cb]
[strallc:1292634] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f740d1e6183]
[strallc:1292634] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f740d1e8093]
[strallc:1292634] [21] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f740d1e8c57]
[strallc:1292634] [22] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x562f880adb7f]
[strallc:1292634] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f740c029d90]
[strallc:1292634] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f740c029e40]
[strallc:1292634] [25] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x562f880adc75]
[strallc:1292634] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Nov 04 04:59 MDT
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runBLASUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.83e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (5.09e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.18e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.31e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (4.14e-06 sec)
[strallc:1292640] *** Process received signal ***
[strallc:1292640] Signal: Floating point exception (8)
[strallc:1292640] Signal code: Invalid floating point operation (7)
[strallc:1292640] Failing at address: 0x7f3c8fb48120
[strallc:1292640] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3c9f242520]
[strallc:1292640] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3c8fb48120]
[strallc:1292640] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3c8fac8c1a]
[strallc:1292640] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3c8fb683e3]
[strallc:1292640] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3c8f864a13]
[strallc:1292640] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3c8f920ce5]
[strallc:1292640] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3c906f12c3]
[strallc:1292640] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3c906fa7f9]
[strallc:1292640] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3c9069b628]
[strallc:1292640] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3c9069ec2d]
[strallc:1292640] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3c9069eea9]
[strallc:1292640] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3c9f8afd23]
[strallc:1292640] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3c9fda948f]
[strallc:1292640] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3c9fdb8d75]
[strallc:1292640] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3ca053eda5]
[strallc:1292640] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3ca053f285]
[strallc:1292640] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x55dac588eca8]
[strallc:1292640] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3ca050b1cb]
[strallc:1292640] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3ca0511183]
[strallc:1292640] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3ca0513093]
[strallc:1292640] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3ca0513c57]
[strallc:1292640] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BLASUnitTests(main+0x4f)[0x55dac588c9af]
[strallc:1292640] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3c9f229d90]
[strallc:1292640] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3c9f229e40]
[strallc:1292640] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BLASUnitTests(_start+0x25)[0x55dac588caa5]
[strallc:1292640] *** End of error message ***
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
"runBLASUnitTests" end time: Nov 04 04:59 MDT
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runElectroThermalUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.11e-06)

Running unit tests ...

[strallc:1292646] *** Process received signal ***
[strallc:1292646] Signal: Floating point exception (8)
[strallc:1292646] Signal code: Invalid floating point operation (7)
[strallc:1292646] Failing at address: 0x7f7842348120
[strallc:1292646] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7848e42520]
[strallc:1292646] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f7842348120]
[strallc:1292646] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f78422c8c1a]
[strallc:1292646] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f78423683e3]
[strallc:1292646] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f7842064a13]
[strallc:1292646] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f7842120ce5]
[strallc:1292646] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f7843ef12c3]
[strallc:1292646] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f7843efa7f9]
[strallc:1292646] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f7843e9b628]
[strallc:1292646] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f7843e9ec2d]
[strallc:1292646] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f7843e9eea9]
[strallc:1292646] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7849996d23]
[strallc:1292646] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f7849f1248f]
[strallc:1292646] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f7849f21d75]
[strallc:1292646] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f7852938da5]
[strallc:1292646] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f7852939285]
[strallc:1292646] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x561a1755b712]
[strallc:1292646] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f78529051cb]
[strallc:1292646] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f785290b183]
[strallc:1292646] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f785290d093]
[strallc:1292646] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f785290dc57]
[strallc:1292646] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x561a1755944f]
[strallc:1292646] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7848e29d90]
[strallc:1292646] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7848e29e40]
[strallc:1292646] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x561a17559545]
[strallc:1292646] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Nov 04 04:59 MDT
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runEllipticNitscheUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.56e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000305 sec)
[strallc:1292652] *** Process received signal ***
[strallc:1292652] Signal: Floating point exception (8)
[strallc:1292652] Signal code: Invalid floating point operation (7)
[strallc:1292652] Failing at address: 0x7f6730548120
[strallc:1292652] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6737042520]
[strallc:1292652] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6730548120]
[strallc:1292652] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f67304c8c1a]
[strallc:1292652] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f67305683e3]
[strallc:1292652] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6730264a13]
[strallc:1292652] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6730320ce5]
[strallc:1292652] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f67320f12c3]
[strallc:1292652] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f67320fa7f9]
[strallc:1292652] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f673209b628]
[strallc:1292652] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f673209ec2d]
[strallc:1292652] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f673209eea9]
[strallc:1292652] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6737b96d23]
[strallc:1292652] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6740ac648f]
[strallc:1292652] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6740ad5d75]
[strallc:1292652] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6740ba5da5]
[strallc:1292652] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6740ba6285]
[strallc:1292652] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x5602f1017d6e]
[strallc:1292652] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6740b721cb]
[strallc:1292652] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6740b78183]
[strallc:1292652] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6740b7a093]
[strallc:1292652] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6740b7ac57]
[strallc:1292652] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x5602f10138df]
[strallc:1292652] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6737029d90]
[strallc:1292652] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6737029e40]
[strallc:1292652] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x5602f10139d5]
[strallc:1292652] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Nov 04 04:59 MDT
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runLinearMaterialModelUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.69e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.00013 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (9.72e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.14e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (5.37e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (4.19e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (3.56e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (3.54e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.64e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3.56e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.05e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (5.12e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000173 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (6.68e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (6.08e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (5.86e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (6.08e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (6.1e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (5.63e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (6.12e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (5.63e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (5.51e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (5.43e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (5.44e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (5.37e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (5.35e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (5.41e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (5.39e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (5.43e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (5.41e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (5.4e-05 sec)

Total Time: 0.00206 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Nov 04 04:59 MDT
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runPlatoMaterialModelUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.38e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000188 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.31e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000155 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.0012 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000128 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00139 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000115 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000298 sec)

Total Time: 0.00363 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Nov 04 04:59 MDT
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runMaterialBasisUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.12e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000312 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000101 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (9.32e-05 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000102 sec)

Total Time: 0.000721 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Nov 04 04:59 MDT
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runReadDataUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.28e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.21e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.87e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.2e-05 sec)
[strallc:1292676] *** Process received signal ***
[strallc:1292676] Signal: Floating point exception (8)
[strallc:1292676] Signal code: Invalid floating point operation (7)
[strallc:1292676] Failing at address: 0x7f5682948120
[strallc:1292676] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5689442520]
[strallc:1292676] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5682948120]
[strallc:1292676] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f56828c8c1a]
[strallc:1292676] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f56829683e3]
[strallc:1292676] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5682664a13]
[strallc:1292676] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5682720ce5]
[strallc:1292676] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f56844f12c3]
[strallc:1292676] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f56844fa7f9]
[strallc:1292676] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f568449b628]
[strallc:1292676] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f568449ec2d]
[strallc:1292676] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f568449eea9]
[strallc:1292676] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5689f73d23]
[strallc:1292676] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5689fe848f]
[strallc:1292676] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5689ff7d75]
[strallc:1292676] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5692df4da5]
[strallc:1292676] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5692df5285]
[strallc:1292676] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x56124eae88f7]
[strallc:1292676] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5692dc11cb]
[strallc:1292676] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5692dc7183]
[strallc:1292676] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5692dc9093]
[strallc:1292676] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5692dc9c57]
[strallc:1292676] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ReadDataUnitTests(main+0x4f)[0x56124eae457f]
[strallc:1292676] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5689429d90]
[strallc:1292676] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5689429e40]
[strallc:1292676] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ReadDataUnitTests(_start+0x25)[0x56124eae4675]
[strallc:1292676] *** End of error message ***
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
"runReadDataUnitTests" end time: Nov 04 04:59 MDT
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runPlatoSpatialModelUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.28e-06)

Running unit tests ...

[strallc:1292682] *** Process received signal ***
[strallc:1292682] Signal: Floating point exception (8)
[strallc:1292682] Signal code: Invalid floating point operation (7)
[strallc:1292682] Failing at address: 0x7f0770f48120
[strallc:1292682] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0777a42520]
[strallc:1292682] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0770f48120]
[strallc:1292682] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0770ec8c1a]
[strallc:1292682] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0770f683e3]
[strallc:1292682] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0770c64a13]
[strallc:1292682] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0770d20ce5]
[strallc:1292682] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0772af12c3]
[strallc:1292682] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0772afa7f9]
[strallc:1292682] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0772a9b628]
[strallc:1292682] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0772a9ec2d]
[strallc:1292682] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0772a9eea9]
[strallc:1292682] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0778596d23]
[strallc:1292682] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f07814d248f]
[strallc:1292682] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f07814e1d75]
[strallc:1292682] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f07815b1da5]
[strallc:1292682] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f07815b2285]
[strallc:1292682] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x144)[0x55d4e1ddfb84]
[strallc:1292682] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f078157e1cb]
[strallc:1292682] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0781584183]
[strallc:1292682] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0781586093]
[strallc:1292682] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0781586c57]
[strallc:1292682] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55d4e1ddd3df]
[strallc:1292682] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0777a29d90]
[strallc:1292682] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0777a29e40]
[strallc:1292682] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55d4e1ddd4d5]
[strallc:1292682] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Nov 04 04:59 MDT
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runElementUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.28e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.64e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (2.85e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.56e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.26e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.1e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.59e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (4.71e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (9.93e-06 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.04e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.45e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.55e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.39e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.36e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000174 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000181 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.37e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.13e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (1.94e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.4e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.89e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000133 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.5e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.29e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.51e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.44e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.53e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (3.1e-06 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (5.68e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (3.26e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.04e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.37e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.87e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.38e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (1.96e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.31e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.69e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.17e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.12e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.42e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (2.99e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.46e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.38e-05 sec)
[strallc:1292688] *** Process received signal ***
[strallc:1292688] Signal: Floating point exception (8)
[strallc:1292688] Signal code: Invalid floating point operation (7)
[strallc:1292688] Failing at address: 0x7f0be0548120
[strallc:1292688] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0befe42520]
[strallc:1292688] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0be0548120]
[strallc:1292688] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0be04c8c1a]
[strallc:1292688] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0be05683e3]
[strallc:1292688] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0be0264a13]
[strallc:1292688] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0be0320ce5]
[strallc:1292688] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0be1cf12c3]
[strallc:1292688] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0be1cfa7f9]
[strallc:1292688] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0be1c9b628]
[strallc:1292688] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0be1c9ec2d]
[strallc:1292688] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0be1c9eea9]
[strallc:1292688] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0bf044ed23]
[strallc:1292688] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0bf094848f]
[strallc:1292688] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0bf0957d75]
[strallc:1292688] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0bf0bf6da5]
[strallc:1292688] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0bf0bf7285]
[strallc:1292688] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x563a93a50788]
[strallc:1292688] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0bf0a9c1cb]
[strallc:1292688] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0bf0aa2183]
[strallc:1292688] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0bf0aa4093]
[strallc:1292688] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0bf0aa4c57]
[strallc:1292688] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElementUnitTests(main+0x4f)[0x563a93a26e9f]
[strallc:1292688] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0befe29d90]
[strallc:1292688] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0befe29e40]
[strallc:1292688] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElementUnitTests(_start+0x25)[0x563a93a26f95]
[strallc:1292688] *** End of error message ***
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
"runElementUnitTests" end time: Nov 04 04:59 MDT
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runPlatoMathTypesUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.43e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000347 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (7.86e-05 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (3.06e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (8.23e-06 sec)

Total Time: 0.000564 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Nov 04 04:59 MDT
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runTensorNormUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.17e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000261 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (9.3e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (7.2e-05 sec)

Total Time: 0.000532 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Nov 04 04:59 MDT
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.03e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (5.34e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (1.96e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.24e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.34e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.09e-06 sec)

Total Time: 0.000107 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Nov 04 04:59 MDT
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runThermostaticUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.02e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.000163 sec)
[strallc:1292712] *** Process received signal ***
[strallc:1292712] Signal: Floating point exception (8)
[strallc:1292712] Signal code: Invalid floating point operation (7)
[strallc:1292712] Failing at address: 0x7f5b30548120
[strallc:1292712] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5b37042520]
[strallc:1292712] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f5b30548120]
[strallc:1292712] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f5b304c8c1a]
[strallc:1292712] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f5b305683e3]
[strallc:1292712] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f5b30264a13]
[strallc:1292712] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f5b30320ce5]
[strallc:1292712] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f5b320f12c3]
[strallc:1292712] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f5b320fa7f9]
[strallc:1292712] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f5b3209b628]
[strallc:1292712] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f5b3209ec2d]
[strallc:1292712] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f5b3209eea9]
[strallc:1292712] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5b38108d23]
[strallc:1292712] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f5b3818948f]
[strallc:1292712] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f5b38198d75]
[strallc:1292712] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f5b40acfda5]
[strallc:1292712] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f5b40ad0285]
[strallc:1292712] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x557883683c58]
[strallc:1292712] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f5b382b91cb]
[strallc:1292712] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f5b382bf183]
[strallc:1292712] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f5b382c1093]
[strallc:1292712] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f5b382c1c57]
[strallc:1292712] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5578836731ef]
[strallc:1292712] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5b37029d90]
[strallc:1292712] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5b37029e40]
[strallc:1292712] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5578836732e5]
[strallc:1292712] *** End of error message ***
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
"runThermostaticUnitTests" end time: Nov 04 04:59 MDT
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runElastostaticUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.55e-06)

Running unit tests ...

[strallc:1292718] *** Process received signal ***
[strallc:1292718] Signal: Floating point exception (8)
[strallc:1292718] Signal code: Invalid floating point operation (7)
[strallc:1292718] Failing at address: 0x7f1b9d948120
[strallc:1292718] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1ba4442520]
[strallc:1292718] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1b9d948120]
[strallc:1292718] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1b9d8c8c1a]
[strallc:1292718] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1b9d9683e3]
[strallc:1292718] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1b9d664a13]
[strallc:1292718] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1b9d720ce5]
[strallc:1292718] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1b9f4f12c3]
[strallc:1292718] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1b9f4fa7f9]
[strallc:1292718] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1b9f49b628]
[strallc:1292718] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1b9f49ec2d]
[strallc:1292718] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1b9f49eea9]
[strallc:1292718] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1ba4f96d23]
[strallc:1292718] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1ba551248f]
[strallc:1292718] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1ba5521d75]
[strallc:1292718] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1badf4bda5]
[strallc:1292718] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1badf4c285]
[strallc:1292718] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55e683e2f323]
[strallc:1292718] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1badf181cb]
[strallc:1292718] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1badf1e183]
[strallc:1292718] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1badf20093]
[strallc:1292718] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1badf20c57]
[strallc:1292718] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticUnitTests(main+0x4f)[0x55e683e1f11f]
[strallc:1292718] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1ba4429d90]
[strallc:1292718] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1ba4429e40]
[strallc:1292718] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticUnitTests(_start+0x25)[0x55e683e1f215]
[strallc:1292718] *** End of error message ***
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
"runElastostaticUnitTests" end time: Nov 04 04:59 MDT
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runElastic_Tet10UnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.91e-06)

Running unit tests ...

[strallc:1292724] *** Process received signal ***
[strallc:1292724] Signal: Floating point exception (8)
[strallc:1292724] Signal code: Invalid floating point operation (7)
[strallc:1292724] Failing at address: 0x7f6d5b548120
[strallc:1292724] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6d62042520]
[strallc:1292724] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6d5b548120]
[strallc:1292724] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6d5b4c8c1a]
[strallc:1292724] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6d5b5683e3]
[strallc:1292724] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6d5b264a13]
[strallc:1292724] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6d5b320ce5]
[strallc:1292724] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6d5d0f12c3]
[strallc:1292724] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6d5d0fa7f9]
[strallc:1292724] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6d5d09b628]
[strallc:1292724] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6d5d09ec2d]
[strallc:1292724] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6d5d09eea9]
[strallc:1292724] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6d63123d23]
[strallc:1292724] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6d631a948f]
[strallc:1292724] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6d631b8d75]
[strallc:1292724] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6d6bae4da5]
[strallc:1292724] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6d6bae5285]
[strallc:1292724] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x557cd58692b3]
[strallc:1292724] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6d632b91cb]
[strallc:1292724] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6d632bf183]
[strallc:1292724] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6d632c1093]
[strallc:1292724] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6d632c1c57]
[strallc:1292724] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x557cd585495f]
[strallc:1292724] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6d62029d90]
[strallc:1292724] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6d62029e40]
[strallc:1292724] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x557cd5854a55]
[strallc:1292724] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Nov 04 04:59 MDT
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runThermoelasticUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.81e-06)

Running unit tests ...

[strallc:1292730] *** Process received signal ***
[strallc:1292730] Signal: Floating point exception (8)
[strallc:1292730] Signal code: Invalid floating point operation (7)
[strallc:1292730] Failing at address: 0x7fe049148120
[strallc:1292730] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fe04fc42520]
[strallc:1292730] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fe049148120]
[strallc:1292730] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fe0490c8c1a]
[strallc:1292730] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fe0491683e3]
[strallc:1292730] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fe048e64a13]
[strallc:1292730] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fe048f20ce5]
[strallc:1292730] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fe04acf12c3]
[strallc:1292730] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fe04acfa7f9]
[strallc:1292730] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fe04ac9b628]
[strallc:1292730] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fe04ac9ec2d]
[strallc:1292730] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fe04ac9eea9]
[strallc:1292730] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7fe050773d23]
[strallc:1292730] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fe0507e848f]
[strallc:1292730] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fe0507f7d75]
[strallc:1292730] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fe059723540]
[strallc:1292730] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x56169afa4c89]
[strallc:1292730] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fe0596f21cb]
[strallc:1292730] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fe0596f8183]
[strallc:1292730] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fe0596fa093]
[strallc:1292730] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fe0596fac57]
[strallc:1292730] [20] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x56169afa190f]
[strallc:1292730] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fe04fc29d90]
[strallc:1292730] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fe04fc29e40]
[strallc:1292730] [23] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x56169afa1a05]
[strallc:1292730] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Nov 04 04:59 MDT
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runAugLagStressUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.75e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (4.44e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.27e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (2.86e-05 sec)
[strallc:1292736] *** Process received signal ***
[strallc:1292736] Signal: Floating point exception (8)
[strallc:1292736] Signal code: Invalid floating point operation (7)
[strallc:1292736] Failing at address: 0x7f0f85d48120
[strallc:1292736] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f0f8c442520]
[strallc:1292736] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f0f85d48120]
[strallc:1292736] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f0f85cc8c1a]
[strallc:1292736] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f0f85d683e3]
[strallc:1292736] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f0f85a64a13]
[strallc:1292736] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f0f85b20ce5]
[strallc:1292736] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f0f86ef12c3]
[strallc:1292736] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f0f86efa7f9]
[strallc:1292736] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f0f86e9b628]
[strallc:1292736] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f0f86e9ec2d]
[strallc:1292736] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f0f86e9eea9]
[strallc:1292736] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f0f8cf96d23]
[strallc:1292736] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f0f9649d48f]
[strallc:1292736] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f0f964acd75]
[strallc:1292736] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f0f9657cda5]
[strallc:1292736] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f0f9657d285]
[strallc:1292736] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55c2ca85b138]
[strallc:1292736] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f0f965491cb]
[strallc:1292736] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f0f9654f183]
[strallc:1292736] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f0f96551093]
[strallc:1292736] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f0f96551c57]
[strallc:1292736] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressUnitTests(main+0x4f)[0x55c2ca85179f]
[strallc:1292736] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f0f8c429d90]
[strallc:1292736] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f0f8c429e40]
[strallc:1292736] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressUnitTests(_start+0x25)[0x55c2ca851895]
[strallc:1292736] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Nov 04 04:59 MDT
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runElectrostaticsUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.85e-06)

Running unit tests ...

[strallc:1292742] *** Process received signal ***
[strallc:1292742] Signal: Floating point exception (8)
[strallc:1292742] Signal code: Invalid floating point operation (7)
[strallc:1292742] Failing at address: 0x7f4238f48120
[strallc:1292742] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f423fa42520]
[strallc:1292742] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f4238f48120]
[strallc:1292742] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f4238ec8c1a]
[strallc:1292742] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f4238f683e3]
[strallc:1292742] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f4238c64a13]
[strallc:1292742] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f4238d20ce5]
[strallc:1292742] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f423aaf12c3]
[strallc:1292742] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f423aafa7f9]
[strallc:1292742] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f423aa9b628]
[strallc:1292742] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f423aa9ec2d]
[strallc:1292742] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f423aa9eea9]
[strallc:1292742] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f4240196d23]
[strallc:1292742] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f4240b6a48f]
[strallc:1292742] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f4240b79d75]
[strallc:1292742] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f42494b5da5]
[strallc:1292742] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f42494b6285]
[strallc:1292742] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55d9387d4748]
[strallc:1292742] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f4240cb91cb]
[strallc:1292742] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f4240cbf183]
[strallc:1292742] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f4240cc1093]
[strallc:1292742] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f4240cc1c57]
[strallc:1292742] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55d9387cf90f]
[strallc:1292742] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f423fa29d90]
[strallc:1292742] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f423fa29e40]
[strallc:1292742] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55d9387cfa05]
[strallc:1292742] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Nov 04 04:59 MDT
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runElectroelasticUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.1e-06)

Running unit tests ...

[strallc:1292748] *** Process received signal ***
[strallc:1292748] Signal: Floating point exception (8)
[strallc:1292748] Signal code: Invalid floating point operation (7)
[strallc:1292748] Failing at address: 0x7f9cf1348120
[strallc:1292748] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9cf7e42520]
[strallc:1292748] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9cf1348120]
[strallc:1292748] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9cf12c8c1a]
[strallc:1292748] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9cf13683e3]
[strallc:1292748] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9cf1064a13]
[strallc:1292748] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9cf1120ce5]
[strallc:1292748] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9cf2ef12c3]
[strallc:1292748] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9cf2efa7f9]
[strallc:1292748] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9cf2e9b628]
[strallc:1292748] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9cf2e9ec2d]
[strallc:1292748] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9cf2e9eea9]
[strallc:1292748] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9cf8973d23]
[strallc:1292748] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9cf89e848f]
[strallc:1292748] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9cf89f7d75]
[strallc:1292748] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9d01914da5]
[strallc:1292748] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9d01915285]
[strallc:1292748] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x557e14978ed3]
[strallc:1292748] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9d018e11cb]
[strallc:1292748] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9d018e7183]
[strallc:1292748] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9d018e9093]
[strallc:1292748] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9d018e9c57]
[strallc:1292748] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x557e14976f5f]
[strallc:1292748] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9cf7e29d90]
[strallc:1292748] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9cf7e29e40]
[strallc:1292748] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x557e14977055]
[strallc:1292748] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Nov 04 04:59 MDT
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runSolutionFunctionUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.04e-06)

Running unit tests ...

[strallc:1292754] *** Process received signal ***
[strallc:1292754] Signal: Floating point exception (8)
[strallc:1292754] Signal code: Invalid floating point operation (7)
[strallc:1292754] Failing at address: 0x7fee3a748120
[strallc:1292754] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fee41242520]
[strallc:1292754] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fee3a748120]
[strallc:1292754] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fee3a6c8c1a]
[strallc:1292754] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fee3a7683e3]
[strallc:1292754] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fee3a464a13]
[strallc:1292754] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fee3a520ce5]
[strallc:1292754] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fee3c2f12c3]
[strallc:1292754] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fee3c2fa7f9]
[strallc:1292754] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fee3c29b628]
[strallc:1292754] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fee3c29ec2d]
[strallc:1292754] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fee3c29eea9]
[strallc:1292754] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7fee42346d23]
[strallc:1292754] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fee4ac9748f]
[strallc:1292754] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fee4aca6d75]
[strallc:1292754] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7fee4ad04540]
[strallc:1292754] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x55b25636f562]
[strallc:1292754] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fee424b91cb]
[strallc:1292754] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fee424bf183]
[strallc:1292754] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fee424c1093]
[strallc:1292754] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fee424c1c57]
[strallc:1292754] [20] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x55b25636d84f]
[strallc:1292754] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fee41229d90]
[strallc:1292754] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fee41229e40]
[strallc:1292754] [23] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x55b25636d945]
[strallc:1292754] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Nov 04 04:59 MDT
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runSolverInterfaceUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.87e-06)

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
             time for numeric factorization:                    0.000039 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000038 s

TachoSolver: Release
====================
[Passed] (0.000557 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000166 sec)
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
             total time spent:                                  0.000003 s

TachoSolver: Release
====================
[Passed] (0.000157 sec)
[strallc:1292760] *** Process received signal ***
[strallc:1292760] Signal: Floating point exception (8)
[strallc:1292760] Signal code: Invalid floating point operation (7)
[strallc:1292760] Failing at address: 0x7f573a348120
[strallc:1292760] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f5740642520]
[strallc:1292760] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f573a348120]
[strallc:1292760] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f573a2c8c1a]
[strallc:1292760] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f573a3683e3]
[strallc:1292760] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f573a064a13]
[strallc:1292760] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f573a120ce5]
[strallc:1292760] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f573b4f12c3]
[strallc:1292760] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f573b4fa7f9]
[strallc:1292760] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f573b49b628]
[strallc:1292760] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f573b49ec2d]
[strallc:1292760] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f573b49eea9]
[strallc:1292760] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f5741757d23]
[strallc:1292760] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f574245048f]
[strallc:1292760] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f574245fd75]
[strallc:1292760] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f574ad78da5]
[strallc:1292760] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f574ad79285]
[strallc:1292760] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x560a88990b56]
[strallc:1292760] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f57418b91cb]
[strallc:1292760] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f57418bf183]
[strallc:1292760] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f57418c1093]
[strallc:1292760] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f57418c1c57]
[strallc:1292760] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x560a88982fff]
[strallc:1292760] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f5740629d90]
[strallc:1292760] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f5740629e40]
[strallc:1292760] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x560a889830f5]
[strallc:1292760] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Nov 04 04:59 MDT
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runAugLagStressCriterionUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.77e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000196 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (6.04e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000235 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.51e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.52e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.2e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.04e-05 sec)
[strallc:1292766] *** Process received signal ***
[strallc:1292766] Signal: Floating point exception (8)
[strallc:1292766] Signal code: Invalid floating point operation (7)
[strallc:1292766] Failing at address: 0x7f12d8d48120
[strallc:1292766] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f12df442520]
[strallc:1292766] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f12d8d48120]
[strallc:1292766] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f12d8cc8c1a]
[strallc:1292766] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f12d8d683e3]
[strallc:1292766] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f12d8a64a13]
[strallc:1292766] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f12d8b20ce5]
[strallc:1292766] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f12d9ef12c3]
[strallc:1292766] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f12d9efa7f9]
[strallc:1292766] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f12d9e9b628]
[strallc:1292766] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f12d9e9ec2d]
[strallc:1292766] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f12d9e9eea9]
[strallc:1292766] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f12dfb96d23]
[strallc:1292766] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f12e054048f]
[strallc:1292766] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f12e054fd75]
[strallc:1292766] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f12e94a6da5]
[strallc:1292766] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f12e94a7285]
[strallc:1292766] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55dee5375c98]
[strallc:1292766] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f12e0cb91cb]
[strallc:1292766] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f12e0cbf183]
[strallc:1292766] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f12e0cc1093]
[strallc:1292766] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f12e0cc1c57]
[strallc:1292766] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x55dee536ce1f]
[strallc:1292766] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f12df429d90]
[strallc:1292766] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f12df429e40]
[strallc:1292766] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x55dee536cf15]
[strallc:1292766] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Nov 04 04:59 MDT
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runMultipointConstraintUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.36e-06)

Running unit tests ...

[strallc:1292772] *** Process received signal ***
[strallc:1292772] Signal: Floating point exception (8)
[strallc:1292772] Signal code: Invalid floating point operation (7)
[strallc:1292772] Failing at address: 0x7f1423348120
[strallc:1292772] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1429a42520]
[strallc:1292772] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1423348120]
[strallc:1292772] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f14232c8c1a]
[strallc:1292772] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f14233683e3]
[strallc:1292772] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1423064a13]
[strallc:1292772] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1423120ce5]
[strallc:1292772] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f14244f12c3]
[strallc:1292772] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f14244fa7f9]
[strallc:1292772] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f142449b628]
[strallc:1292772] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f142449ec2d]
[strallc:1292772] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f142449eea9]
[strallc:1292772] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f142b227d23]
[strallc:1292772] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f142b2ad48f]
[strallc:1292772] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f142b2bcd75]
[strallc:1292772] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1433c74da5]
[strallc:1292772] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1433c75285]
[strallc:1292772] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x562ba9faa80f]
[strallc:1292772] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f142b3e01cb]
[strallc:1292772] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f142b3e6183]
[strallc:1292772] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f142b3e8093]
[strallc:1292772] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f142b3e8c57]
[strallc:1292772] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x562ba9fa6d5f]
[strallc:1292772] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1429a29d90]
[strallc:1292772] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1429a29e40]
[strallc:1292772] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x562ba9fa6e55]
[strallc:1292772] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Nov 04 04:59 MDT
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.18e-06)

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
             time for numeric factorization:                    0.000037 s
             total time spent:                                  0.000071 s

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
[Passed] (0.0074 sec)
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
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000005 s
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

TachoSolver: Release
====================
[Passed] (0.00414 sec)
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
             time for numeric factorization:                    0.000049 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000019 s
             total time spent:                                  0.000020 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.741657e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000027 s
             total time spent:                                  0.000035 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000008 s
             total time spent:                                  0.000009 s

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
             total time spent:                                  0.000032 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.618416e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.844369e-13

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001841e-01	Residual norm: 2.865706e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.551503e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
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
             time for copying A into supernodes:                0.000006 s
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
             total time spent:                                  0.000031 s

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
             time for copying A into supernodes:                0.000006 s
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
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000010 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000018 s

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
[Passed] (0.0251 sec)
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
             time for numeric factorization:                    0.000004 s
             total time spent:                                  0.000009 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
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
             time for copying A into supernodes:                0.000006 s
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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.603116e-12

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
             total time spent:                                  0.000032 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000007 s
             total time spent:                                  0.000008 s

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
             total time spent:                                  0.000008 s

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
             time for copying A into supernodes:                0.000006 s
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
             total time spent:                                  0.000008 s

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
[Passed] (0.019 sec)

Total Time: 0.0636 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Nov 04 04:59 MDT
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.4e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (5.94e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.03e-05 sec)
[strallc:1292784] *** Process received signal ***
[strallc:1292784] Signal: Floating point exception (8)
[strallc:1292784] Signal code: Invalid floating point operation (7)
[strallc:1292784] Failing at address: 0x7f6dd3148120
[strallc:1292784] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6dd9c42520]
[strallc:1292784] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6dd3148120]
[strallc:1292784] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6dd30c8c1a]
[strallc:1292784] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6dd31683e3]
[strallc:1292784] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6dd2e64a13]
[strallc:1292784] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6dd2f20ce5]
[strallc:1292784] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f6dd4cf12c3]
[strallc:1292784] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f6dd4cfa7f9]
[strallc:1292784] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f6dd4c9b628]
[strallc:1292784] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f6dd4c9ec2d]
[strallc:1292784] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f6dd4c9eea9]
[strallc:1292784] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6dda2afd23]
[strallc:1292784] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f6ddad7848f]
[strallc:1292784] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f6ddad87d75]
[strallc:1292784] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6de360eda5]
[strallc:1292784] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6de360f285]
[strallc:1292784] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x5647f1db774b]
[strallc:1292784] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6ddade01cb]
[strallc:1292784] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6ddade6183]
[strallc:1292784] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6ddade8093]
[strallc:1292784] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6ddade8c57]
[strallc:1292784] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x5647f1da729f]
[strallc:1292784] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6dd9c29d90]
[strallc:1292784] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6dd9c29e40]
[strallc:1292784] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x5647f1da7395]
[strallc:1292784] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Nov 04 04:59 MDT
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.98e-06)

Running unit tests ...

[strallc:1292790] *** Process received signal ***
[strallc:1292790] Signal: Floating point exception (8)
[strallc:1292790] Signal code: Invalid floating point operation (7)
[strallc:1292790] Failing at address: 0x7fd01bb48120
[strallc:1292790] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd022642520]
[strallc:1292790] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd01bb48120]
[strallc:1292790] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd01bac8c1a]
[strallc:1292790] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd01bb683e3]
[strallc:1292790] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd01b864a13]
[strallc:1292790] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd01b920ce5]
[strallc:1292790] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd01d6f12c3]
[strallc:1292790] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd01d6fa7f9]
[strallc:1292790] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd01d69b628]
[strallc:1292790] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd01d69ec2d]
[strallc:1292790] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd01d69eea9]
[strallc:1292790] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd022cafd23]
[strallc:1292790] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd02373648f]
[strallc:1292790] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd023745d75]
[strallc:1292790] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd02bfc6da5]
[strallc:1292790] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd02bfc7285]
[strallc:1292790] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55eef7005888]
[strallc:1292790] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd0237e01cb]
[strallc:1292790] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd0237e6183]
[strallc:1292790] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd0237e8093]
[strallc:1292790] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd0237e8c57]
[strallc:1292790] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x55eef6fe7aef]
[strallc:1292790] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd022629d90]
[strallc:1292790] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd022629e40]
[strallc:1292790] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x55eef6fe7be5]
[strallc:1292790] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Nov 04 04:59 MDT
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runHelmholtzFilterUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.69e-06)

Running unit tests ...

[strallc:1292796] *** Process received signal ***
[strallc:1292796] Signal: Floating point exception (8)
[strallc:1292796] Signal code: Invalid floating point operation (7)
[strallc:1292796] Failing at address: 0x7f3e31b48120
[strallc:1292796] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3e38242520]
[strallc:1292796] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3e31b48120]
[strallc:1292796] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3e31ac8c1a]
[strallc:1292796] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3e31b683e3]
[strallc:1292796] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3e31864a13]
[strallc:1292796] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3e31920ce5]
[strallc:1292796] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3e32cf12c3]
[strallc:1292796] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3e32cfa7f9]
[strallc:1292796] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3e32c9b628]
[strallc:1292796] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3e32c9ec2d]
[strallc:1292796] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3e32c9eea9]
[strallc:1292796] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3e38996d23]
[strallc:1292796] [12] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3e39a5148f]
[strallc:1292796] [13] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3e39a60d75]
[strallc:1292796] [14] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3e422eeda5]
[strallc:1292796] [15] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3e422ef285]
[strallc:1292796] [16] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55e6480b6033]
[strallc:1292796] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3e39ab91cb]
[strallc:1292796] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3e39abf183]
[strallc:1292796] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3e39ac1093]
[strallc:1292796] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-vwjvuuvrpd4uji6j3d24dg3jdbsa53st/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3e39ac1c57]
[strallc:1292796] [21] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55e6480adbef]
[strallc:1292796] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3e38229d90]
[strallc:1292796] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3e38229e40]
[strallc:1292796] [24] /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55e6480adce5]
[strallc:1292796] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Nov 04 04:59 MDT
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runTachoSolverUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 9.6e-07)

Running unit tests ...

0. tachoSolver_Test1_UnitTest ... number of rows = 4
testing double type (symmetric matrix)------------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 2.4675e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 4.133e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000015 s
             time for numeric factorization:                    0.000040 s
             total time spent:                                  0.000055 s

ExternalInterface:: factorize time 6.9712e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000034 s
             total time spent:                                  0.000039 s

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

tacho:: solve time (10) = 0.000210067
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

tacho:: solve time (10) = 0.000173017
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

ExternalInterface:: analyze time 1.0026e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 1.337e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000034 s
             total time spent:                                  0.000035 s

ExternalInterface:: factorize time 4.9426e-05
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

tacho:: solve time (10) = 0.0001912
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

tacho:: solve time (10) = 0.000155948
tacho:: relative error = 2.17102e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.00107 sec)

Total Time: 0.00114 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Nov 04 04:59 MDT
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests
"runMeshMapUnitTests" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.91e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0132 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00588 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00286 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00117 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.0053 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (6.03e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.89e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00345 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00347 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00335 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/MFNT_Morph/analyze/src/Plato_MeshMap.hpp
FUNCTION: void Plato::Geometry::MeshMap<ScalarT>::setMatrixValues(Plato::Mesh, Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT, Plato::Geometry::MeshMap<ScalarT>::VectorArrayT, Plato::Geometry::MeshMap<ScalarT>::SparseMatrix&) [with ElementT = Plato::Quad4; ScalarT = double; Plato::Mesh = std::shared_ptr<Plato::EngineMesh>; Plato::Geometry::MeshMap<ScalarT>::IntegerArrayT = Kokkos::View<int*, Kokkos::HostSpace>; Plato::Geometry::MeshMap<ScalarT>::VectorArrayT = Kokkos::View<double**, Kokkos::LayoutRight, Kokkos::HostSpace>]
LINE:269
MESSAGE: WARNING: NO PARENT ELEMENT COULD BE FOUND FOR AT LEAST ONE MAPPED NODE IN MESH MAP. TRY INCREASING SEARCH TOLERANCE 



 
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
 Location: /projects/MFNT_Morph/analyze/unit_tests/PlatoMeshMapTests.cpp:949
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00373 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00349 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00127 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00353 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.216 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.23 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

Total Time: 8.53 sec

Summary: total = 17, run = 17, passed = 16, failed = 1

End Result: TEST FAILED
--------------------------------------------------------------------------
Primary job  terminated normally, but 1 process returned
a non-zero exit code. Per user-direction, the job has been aborted.
--------------------------------------------------------------------------
--------------------------------------------------------------------------
mpirun detected that one or more processes exited with non-zero status, thus causing
the job to be terminated. The first process to do so was:

  Process name: [[49944,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.77 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Nov 04 04:59 MDT
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-mokenxc/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Nov 04 04:59 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 6e-06)

Running unit tests ...

0. PlatoTestBamG_matches_UnitTest ... [Passed] (1.6e-05 sec)
1. PlatoTestBamG_isSame_UnitTest ... [Passed] (1e-05 sec)
2. PlatoTestBamG_indexMap_Hex8_UnitTest ... [Passed] (4e-06 sec)
3. PlatoTestBamG_generateCoords_Hex8_UnitTest ... [Passed] (1.1e-05 sec)
4. PlatoTestBamG_generateCoords_Tet4_UnitTest ... [Passed] (4e-06 sec)
5. PlatoTestBamG_generateCoords_Quad4_UnitTest ... [Passed] (3e-06 sec)
6. PlatoTestBamG_generateCoords_Tri3_UnitTest ... [Passed] (4e-06 sec)
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (2e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (4e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (2e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (3e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (2e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000156 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (2.9e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.3e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.4e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.5e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.4e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (1.9e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (1.7e-05 sec)

Total Time: 0.000637 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Nov 04 04:59 MDT
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Nov 04 04:59 MDT
