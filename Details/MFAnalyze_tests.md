Start testing: Oct 31 09:35 MDT
----------------------------------------------------------
1/31 Testing: runPlatoMathHelpersUnitTests
1/31 Test: runPlatoMathHelpersUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoMathHelpersUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runPlatoMathHelpersUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.92e-06)

Running unit tests ...

[strallc:3180513] *** Process received signal ***
[strallc:3180513] Signal: Floating point exception (8)
[strallc:3180513] Signal code: Invalid floating point operation (7)
[strallc:3180513] Failing at address: 0x7fb2c1f48120
[strallc:3180513] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb2c8442520]
[strallc:3180513] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb2c1f48120]
[strallc:3180513] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb2c1ec8c1a]
[strallc:3180513] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb2c1f683e3]
[strallc:3180513] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb2c1c64a13]
[strallc:3180513] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb2c1d20ce5]
[strallc:3180513] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb2c34f12c3]
[strallc:3180513] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb2c34fa7f9]
[strallc:3180513] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb2c349b628]
[strallc:3180513] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb2c349ec2d]
[strallc:3180513] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb2c349eea9]
[strallc:3180513] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb2c8aafd23]
[strallc:3180513] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb2c953648f]
[strallc:3180513] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb2c9545d75]
[strallc:3180513] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb2d1dc7da5]
[strallc:3180513] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb2d1dc8285]
[strallc:3180513] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoMathHelpersUnitTests(+0x675f6)[0x555c63ef65f6]
[strallc:3180513] [17] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoMathHelpersUnitTests(_ZNK14PlatoUnitTests65PlatoAnalyzeUnitTests_PlatoMathHelpers_FromToBlockMatrix_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3d)[0x555c63ef800d]
[strallc:3180513] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb2c95e01cb]
[strallc:3180513] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb2c95e6183]
[strallc:3180513] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb2c95e8093]
[strallc:3180513] [21] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb2c95e8c57]
[strallc:3180513] [22] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoMathHelpersUnitTests(main+0x4f)[0x555c63eceb7f]
[strallc:3180513] [23] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb2c8429d90]
[strallc:3180513] [24] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb2c8429e40]
[strallc:3180513] [25] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoMathHelpersUnitTests(_start+0x25)[0x555c63ecec75]
[strallc:3180513] *** End of error message ***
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
"runPlatoMathHelpersUnitTests" end time: Oct 31 09:35 MDT
"runPlatoMathHelpersUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

2/31 Testing: runBLASUnitTests
2/31 Test: runBLASUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BLASUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runBLASUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.03e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMathHelpers_abs_UnitTest ... [Passed] (6.31e-05 sec)
1. PlatoAnalyzeUnitTests_PlatoMathHelpers_dot_UnitTest ... [Passed] (2.36e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMathHelpers_norm_UnitTest ... [Passed] (1.03e-05 sec)
3. PlatoAnalyzeUnitTests_PlatoMathHelpers_sum_UnitTest ... [Passed] (5.71e-06 sec)
[strallc:3180519] *** Process received signal ***
[strallc:3180519] Signal: Floating point exception (8)
[strallc:3180519] Signal code: Invalid floating point operation (7)
[strallc:3180519] Failing at address: 0x7f1497b48120
[strallc:3180519] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f14a6c42520]
[strallc:3180519] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1497b48120]
[strallc:3180519] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1497ac8c1a]
[strallc:3180519] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1497b683e3]
[strallc:3180519] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1497864a13]
[strallc:3180519] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1497920ce5]
[strallc:3180519] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f14986f12c3]
[strallc:3180519] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f14986fa7f9]
[strallc:3180519] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f149869b628]
[strallc:3180519] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f149869ec2d]
[strallc:3180519] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f149869eea9]
[strallc:3180519] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f14a6e70d23]
[strallc:3180519] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f14a730148f]
[strallc:3180519] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f14a7310d75]
[strallc:3180519] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f14a7ebdda5]
[strallc:3180519] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f14a7ebe285]
[strallc:3180519] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BLASUnitTests(_ZNK9BLASTests52PlatoAnalyzeUnitTests_PlatoMathHelpers_fill_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xf8)[0x5562f7c26ca8]
[strallc:3180519] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f14a7e8c1cb]
[strallc:3180519] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f14a7e92183]
[strallc:3180519] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f14a7e94093]
[strallc:3180519] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f14a7e94c57]
[strallc:3180519] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BLASUnitTests(main+0x4f)[0x5562f7c249af]
[strallc:3180519] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f14a6c29d90]
[strallc:3180519] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f14a6c29e40]
[strallc:3180519] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BLASUnitTests(_start+0x25)[0x5562f7c24aa5]
[strallc:3180519] *** End of error message ***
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
"runBLASUnitTests" end time: Oct 31 09:35 MDT
"runBLASUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

3/31 Testing: runElectroThermalUnitTests
3/31 Test: runElectroThermalUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroThermalUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runElectroThermalUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.05e-06)

Running unit tests ...

[strallc:3180525] *** Process received signal ***
[strallc:3180525] Signal: Floating point exception (8)
[strallc:3180525] Signal code: Invalid floating point operation (7)
[strallc:3180525] Failing at address: 0x7f6621f48120
[strallc:3180525] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6628442520]
[strallc:3180525] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6621f48120]
[strallc:3180525] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f6621ec8c1a]
[strallc:3180525] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f6621f683e3]
[strallc:3180525] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6621c64a13]
[strallc:3180525] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6621d20ce5]
[strallc:3180525] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f66234f12c3]
[strallc:3180525] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f66234fa7f9]
[strallc:3180525] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f662349b628]
[strallc:3180525] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f662349ec2d]
[strallc:3180525] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f662349eea9]
[strallc:3180525] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f6628b96d23]
[strallc:3180525] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f662952048f]
[strallc:3180525] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f662952fd75]
[strallc:3180525] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f6631e67da5]
[strallc:3180525] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f6631e68285]
[strallc:3180525] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroThermalUnitTests(_ZNK14ElectroThermal62PlatoAnalyzeUnitTests_FactoryVolumetricForceEvaluator_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x102)[0x55e2ed792712]
[strallc:3180525] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f6631d0d1cb]
[strallc:3180525] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6631d13183]
[strallc:3180525] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6631d15093]
[strallc:3180525] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6631d15c57]
[strallc:3180525] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroThermalUnitTests(main+0x4f)[0x55e2ed79044f]
[strallc:3180525] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6628429d90]
[strallc:3180525] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6628429e40]
[strallc:3180525] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroThermalUnitTests(_start+0x25)[0x55e2ed790545]
[strallc:3180525] *** End of error message ***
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
"runElectroThermalUnitTests" end time: Oct 31 09:35 MDT
"runElectroThermalUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

4/31 Testing: runEllipticNitscheUnitTests
4/31 Test: runEllipticNitscheUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/EllipticNitscheUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runEllipticNitscheUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.55e-06)

Running unit tests ...

0. EllipticNitscheTests_MaterialIsotropicElastic_UnitTest ... [Passed] (0.000287 sec)
[strallc:3180531] *** Process received signal ***
[strallc:3180531] Signal: Floating point exception (8)
[strallc:3180531] Signal code: Invalid floating point operation (7)
[strallc:3180531] Failing at address: 0x7fbe83748120
[strallc:3180531] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbe89c42520]
[strallc:3180531] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbe83748120]
[strallc:3180531] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbe836c8c1a]
[strallc:3180531] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbe837683e3]
[strallc:3180531] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbe83464a13]
[strallc:3180531] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbe83520ce5]
[strallc:3180531] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbe84cf12c3]
[strallc:3180531] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbe84cfa7f9]
[strallc:3180531] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbe84c9b628]
[strallc:3180531] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbe84c9ec2d]
[strallc:3180531] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbe84c9eea9]
[strallc:3180531] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbe8a2afd23]
[strallc:3180531] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbe8ad3448f]
[strallc:3180531] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbe8ad43d75]
[strallc:3180531] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbe935c3da5]
[strallc:3180531] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbe935c4285]
[strallc:3180531] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/EllipticNitscheUnitTests(_ZNK20EllipticNitscheTests42EllipticNitscheTests_StrainTensor_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8e)[0x556105b10d6e]
[strallc:3180531] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbe8ade01cb]
[strallc:3180531] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbe8ade6183]
[strallc:3180531] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbe8ade8093]
[strallc:3180531] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbe8ade8c57]
[strallc:3180531] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/EllipticNitscheUnitTests(main+0x4f)[0x556105b0c8df]
[strallc:3180531] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbe89c29d90]
[strallc:3180531] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbe89c29e40]
[strallc:3180531] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/EllipticNitscheUnitTests(_start+0x25)[0x556105b0c9d5]
[strallc:3180531] *** End of error message ***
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
"runEllipticNitscheUnitTests" end time: Oct 31 09:35 MDT
"runEllipticNitscheUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

5/31 Testing: runLinearMaterialModelUnitTests
5/31 Test: runLinearMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/LinearMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runLinearMaterialModelUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.04e-06)

Running unit tests ...

0. LinearElasticMaterialTest_Orthotropic1D_UnitTest ... [Passed] (0.000141 sec)
1. LinearElasticMaterialTest_Orthotropic1D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (9.7e-05 sec)
2. LinearElasticMaterialTest_Orthotropic1D_YoungModulusKeyword_Error_UnitTest ... [Passed] (2.48e-05 sec)
3. LinearElasticMaterialTest_Orthotropic2D_UnitTest ... [Passed] (6.17e-05 sec)
4. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioKeyword_Error_UnitTest ... [Passed] (3.18e-05 sec)
5. LinearElasticMaterialTest_Orthotropic2D_ShearModulusKeyword_Error_UnitTest ... [Passed] (2.97e-05 sec)
6. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (2.99e-05 sec)
7. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (3.06e-05 sec)
8. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (3e-05 sec)
9. LinearElasticMaterialTest_Orthotropic2D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (3.36e-05 sec)
10. LinearElasticMaterialTest_Orthotropic2D_PoissonRatioXYCondition_Error_UnitTest ... [Passed] (4.4e-05 sec)
11. LinearElasticMaterialTest_Orthotropic3D_UnitTest ... [Passed] (0.000148 sec)
12. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXKeyword_Error_UnitTest ... [Passed] (5.68e-05 sec)
13. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYKeyword_Error_UnitTest ... [Passed] (5.18e-05 sec)
14. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZKeyword_Error_UnitTest ... [Passed] (4.92e-05 sec)
15. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZKeyword_Error_UnitTest ... [Passed] (5.15e-05 sec)
16. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZKeyword_Error_UnitTest ... [Passed] (5.14e-05 sec)
17. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYKeyword_Error_UnitTest ... [Passed] (4.74e-05 sec)
18. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXYKeyword_Error_UnitTest ... [Passed] (5.16e-05 sec)
19. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioXZKeyword_Error_UnitTest ... [Passed] (4.7e-05 sec)
20. LinearElasticMaterialTest_Orthotropic3D_PoissonsRatioYZKeyword_Error_UnitTest ... [Passed] (4.65e-05 sec)
21. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusXCondition_Error_UnitTest ... [Passed] (4.57e-05 sec)
22. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusYCondition_Error_UnitTest ... [Passed] (4.55e-05 sec)
23. LinearElasticMaterialTest_Orthotropic3D_YoungsModulusZCondition_Error_UnitTest ... [Passed] (4.56e-05 sec)
24. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXYCondition_Error_UnitTest ... [Passed] (4.53e-05 sec)
25. LinearElasticMaterialTest_Orthotropic3D_ShearModulusXZCondition_Error_UnitTest ... [Passed] (4.54e-05 sec)
26. LinearElasticMaterialTest_Orthotropic3D_ShearModulusYZCondition_Error_UnitTest ... [Passed] (4.52e-05 sec)
27. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXYCondition_Error_UnitTest ... [Passed] (4.57e-05 sec)
28. LinearElasticMaterialTest_Orthotropic3D_PoissonRationXZCondition_Error_UnitTest ... [Passed] (4.56e-05 sec)
29. LinearElasticMaterialTest_Orthotropic3D_PoissonRationYZCondition_Error_UnitTest ... [Passed] (4.51e-05 sec)

Total Time: 0.00183 sec

Summary: total = 30, run = 30, passed = 30, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runLinearMaterialModelUnitTests" end time: Oct 31 09:35 MDT
"runLinearMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

6/31 Testing: runPlatoMaterialModelUnitTests
6/31 Test: runPlatoMaterialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoMaterialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runPlatoMaterialModelUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.14e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_PlatoMaterialModel_ScalarFunctor_UnitTest ... [Passed] (0.000181 sec)
1. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorConstant_UnitTest ... [Passed] (1.22e-05 sec)
2. PlatoAnalyzeUnitTests_PlatoMaterialModel_TensorFunctor_UnitTest ... [Passed] (0.000136 sec)
3. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtFunctor_UnitTest ... [Passed] (0.00105 sec)
4. PlatoAnalyzeUnitTests_PlatoMaterialModel_Rank4VoigtConstant_UnitTest ... [Passed] (0.000112 sec)
5. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessFunctor_UnitTest ... [Passed] (0.00108 sec)
6. PlatoAnalyzeUnitTests_PlatoMaterialModel_IsotropicStiffnessConstant_UnitTest ... [Passed] (0.000102 sec)
7. PlatoAnalyzeUnitTests_PlatoMaterialModel_MaterialModel_UnitTest ... [Passed] (0.000262 sec)

Total Time: 0.00306 sec

Summary: total = 8, run = 8, passed = 8, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.25 sec
----------------------------------------------------------
Test Passed.
"runPlatoMaterialModelUnitTests" end time: Oct 31 09:35 MDT
"runPlatoMaterialModelUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

7/31 Testing: runMaterialBasisUnitTests
7/31 Test: runMaterialBasisUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/MaterialBasisUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runMaterialBasisUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.63e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_MaterialBasis_Parse_3D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00, 0.00000000000000000e+00}



REPORT: Reading basis
Normalizing vector{2.00000000000000000e+00, 0.00000000000000000e+00, 0.00000000000000000e+00}

[Passed] (0.000328 sec)
1. PlatoAnalyzeUnitTests_MaterialBasis_Parse_2D_UnitTest ... 

REPORT: Reading basis
Normalizing vector{0.00000000000000000e+00, -2.00000000000000000e+00}

[Passed] (0.000107 sec)
2. PlatoAnalyzeUnitTests_MaterialBasis_TransformVector_3D_UnitTest ... [Passed] (0.0001 sec)
3. PlatoAnalyzeUnitTests_MaterialBasis_TransformTensorFromBasis_3D_UnitTest ... [Passed] (0.000115 sec)

Total Time: 0.000765 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.16 sec
----------------------------------------------------------
Test Passed.
"runMaterialBasisUnitTests" end time: Oct 31 09:35 MDT
"runMaterialBasisUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

8/31 Testing: runReadDataUnitTests
8/31 Test: runReadDataUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ReadDataUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runReadDataUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.04e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_getFileExtensionV_UnitTest ... [Passed] (5.81e-06 sec)
1. PlatoAnalyzeUnitTests_trim_UnitTest ... [Passed] (4.26e-06 sec)
2. PlatoAnalyzeUnitTests_split_UnitTest ... [Passed] (1.06e-05 sec)
[strallc:3180555] *** Process received signal ***
[strallc:3180555] Signal: Floating point exception (8)
[strallc:3180555] Signal code: Invalid floating point operation (7)
[strallc:3180555] Failing at address: 0x7f736a748120
[strallc:3180555] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f7370c42520]
[strallc:3180555] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f736a748120]
[strallc:3180555] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f736a6c8c1a]
[strallc:3180555] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f736a7683e3]
[strallc:3180555] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f736a464a13]
[strallc:3180555] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f736a520ce5]
[strallc:3180555] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f736bcf12c3]
[strallc:3180555] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f736bcfa7f9]
[strallc:3180555] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f736bc9b628]
[strallc:3180555] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f736bc9ec2d]
[strallc:3180555] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f736bc9eea9]
[strallc:3180555] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f7371796d23]
[strallc:3180555] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f737a4f848f]
[strallc:3180555] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f737a507d75]
[strallc:3180555] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f737a67fda5]
[strallc:3180555] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f737a680285]
[strallc:3180555] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ReadDataUnitTests(_ZNK14PlatoUnitTests38PlatoAnalyzeUnitTests_readCSV_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x3f7)[0x5591f6a688f7]
[strallc:3180555] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f737a64c1cb]
[strallc:3180555] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f737a652183]
[strallc:3180555] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f737a654093]
[strallc:3180555] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f737a654c57]
[strallc:3180555] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ReadDataUnitTests(main+0x4f)[0x5591f6a6457f]
[strallc:3180555] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f7370c29d90]
[strallc:3180555] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f7370c29e40]
[strallc:3180555] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ReadDataUnitTests(_start+0x25)[0x5591f6a64675]
[strallc:3180555] *** End of error message ***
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
"runReadDataUnitTests" end time: Oct 31 09:35 MDT
"runReadDataUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

9/31 Testing: runPlatoSpatialModelUnitTests
9/31 Test: runPlatoSpatialModelUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoSpatialModelUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runPlatoSpatialModelUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.12e-06)

Running unit tests ...

[strallc:3180561] *** Process received signal ***
[strallc:3180561] Signal: Floating point exception (8)
[strallc:3180561] Signal code: Invalid floating point operation (7)
[strallc:3180561] Failing at address: 0x7f8096f48120
[strallc:3180561] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f809d442520]
[strallc:3180561] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f8096f48120]
[strallc:3180561] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f8096ec8c1a]
[strallc:3180561] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f8096f683e3]
[strallc:3180561] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f8096c64a13]
[strallc:3180561] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f8096d20ce5]
[strallc:3180561] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f80984f12c3]
[strallc:3180561] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f80984fa7f9]
[strallc:3180561] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f809849b628]
[strallc:3180561] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f809849ec2d]
[strallc:3180561] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f809849eea9]
[strallc:3180561] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f809df96d23]
[strallc:3180561] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f809e53248f]
[strallc:3180561] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f809e541d75]
[strallc:3180561] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f80a6f50da5]
[strallc:3180561] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f80a6f51285]
[strallc:3180561] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoSpatialModelUnitTests(_ZNK14PlatoUnitTests40PlatoAnalyzeUnitTests_PlatoMask_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x144)[0x55824e15bb84]
[strallc:3180561] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f80a6f1d1cb]
[strallc:3180561] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f80a6f23183]
[strallc:3180561] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f80a6f25093]
[strallc:3180561] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f80a6f25c57]
[strallc:3180561] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoSpatialModelUnitTests(main+0x4f)[0x55824e1593df]
[strallc:3180561] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f809d429d90]
[strallc:3180561] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f809d429e40]
[strallc:3180561] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoSpatialModelUnitTests(_start+0x25)[0x55824e1594d5]
[strallc:3180561] *** End of error message ***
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
"runPlatoSpatialModelUnitTests" end time: Oct 31 09:35 MDT
"runPlatoSpatialModelUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

10/31 Testing: runElementUnitTests
10/31 Test: runElementUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElementUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runElementUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.29e-05)

Running unit tests ...

0. Bar2_Bar2_Constants_UnitTest ... [Passed] (3.93e-06 sec)
1. Bar2_MechanicsBar2_Constants_UnitTest ... [Passed] (3.07e-06 sec)
2. Bar2_BasisFunctions_UnitTest ... [Passed] (2.51e-05 sec)
3. Bar2_BasisFunctionGradients_UnitTest ... [Passed] (1.09e-05 sec)
4. Bar3_Bar3_Constants_UnitTest ... [Passed] (2.17e-06 sec)
5. Bar3_MechanicsBar3_Constants_UnitTest ... [Passed] (2.41e-06 sec)
6. Bar3_Bar3_BasisFunctions_UnitTest ... [Passed] (5.02e-06 sec)
7. Bar3_Bar3_BasisFunctionGradients_UnitTest ... [Passed] (1.04e-05 sec)
8. Hex27_Hex27_Constants_UnitTest ... [Passed] (3.03e-06 sec)
9. Hex27_MechanicsHex27_Constants_UnitTest ... [Passed] (2.49e-06 sec)
10. Hex27_MechanicsHex27_CubWeightsSum_UnitTest ... [Passed] (3.85e-06 sec)
11. Hex27_MechanicsHex27_FaceCubPoints_UnitTest ... [Passed] (5.75e-05 sec)
12. Hex27_Hex27_FaceCubWeights_UnitTest ... [Passed] (5.76e-06 sec)
13. Hex27_BasisFunctions_UnitTest ... [Passed] (0.000179 sec)
14. Hex27_BasisFunctionGradients_UnitTest ... [Passed] (0.000186 sec)
15. Hex8_Hex8_Constants_UnitTest ... [Passed] (1.43e-06 sec)
16. Hex8_MechanicsHex8_Constants_UnitTest ... [Passed] (3.24e-06 sec)
17. Hex8_MechanicsHex8_FaceCubPoints_UnitTest ... [Passed] (2.02e-05 sec)
18. Hex8_Hex8_FaceCubWeights_UnitTest ... [Passed] (3.65e-06 sec)
19. Hex8_MechanicsHex8_CubWeightsSum_UnitTest ... [Passed] (2.85e-06 sec)
20. Hex8_BasisFunctions_UnitTest ... [Passed] (0.000136 sec)
21. Hex8_BasisFunctionGradients_UnitTest ... [Passed] (5.69e-05 sec)
22. Hex8_JacobianParentCoords_UnitTest ... [Passed] (2.29e-05 sec)
23. Quad4_Quad4_Constants_UnitTest ... [Passed] (2.71e-06 sec)
24. Quad4_MechanicsQuad4_Constants_UnitTest ... [Passed] (2.49e-06 sec)
25. Quad4_MechanicsQuad4_FaceCubPoints_UnitTest ... [Passed] (6.73e-06 sec)
26. Quad4_Quad4_FaceCubWeights_UnitTest ... [Passed] (1.53e-05 sec)
27. Quad4_BasisFunctions_UnitTest ... [Passed] (6.2e-06 sec)
28. Quad4_BasisFunctionGradients_UnitTest ... [Passed] (2.06e-05 sec)
29. Quad9_Quad9_Constants_UnitTest ... [Passed] (2.07e-06 sec)
30. Quad9_Quad9_FaceCubPoints_UnitTest ... [Passed] (8.81e-06 sec)
31. Quad9_Quad9_FaceCubWeights_UnitTest ... [Passed] (3.2e-06 sec)
32. Quad9_MechanicsQuad9_Constants_UnitTest ... [Passed] (2.45e-06 sec)
33. Quad9_BasisFunctions_UnitTest ... [Passed] (2.02e-05 sec)
34. Quad9_BasisFunctionGradients_UnitTest ... [Passed] (4.43e-05 sec)
35. Tet10_Tet10_Constants_UnitTest ... [Passed] (2.51e-06 sec)
36. Tet10_Tet10_FaceCubPoints_UnitTest ... [Passed] (1.18e-05 sec)
37. Tet10_Tet10_FaceCubWeights_UnitTest ... [Passed] (3.11e-06 sec)
38. Tet10_MechanicsTet10_Constants_UnitTest ... [Passed] (2.52e-06 sec)
39. Tet10_MechanicsTet10_CubWeightsSum_UnitTest ... [Passed] (3.02e-06 sec)
40. Tet10_BasisFunctions_UnitTest ... [Passed] (2.6e-05 sec)
41. Tet10_BasisFunctionGradients_UnitTest ... [Passed] (6.52e-05 sec)
[strallc:3180567] *** Process received signal ***
[strallc:3180567] Signal: Floating point exception (8)
[strallc:3180567] Signal code: Invalid floating point operation (7)
[strallc:3180567] Failing at address: 0x7fbe16348120
[strallc:3180567] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fbe25642520]
[strallc:3180567] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fbe16348120]
[strallc:3180567] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fbe162c8c1a]
[strallc:3180567] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fbe163683e3]
[strallc:3180567] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fbe16064a13]
[strallc:3180567] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fbe16120ce5]
[strallc:3180567] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fbe174f12c3]
[strallc:3180567] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fbe174fa7f9]
[strallc:3180567] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fbe1749b628]
[strallc:3180567] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fbe1749ec2d]
[strallc:3180567] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fbe1749eea9]
[strallc:3180567] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7fbe25870d23]
[strallc:3180567] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fbe25cc248f]
[strallc:3180567] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fbe25cd1d75]
[strallc:3180567] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fbe26379da5]
[strallc:3180567] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fbe2637a285]
[strallc:3180567] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElementUnitTests(_ZNK34Tet10_IntegrateExpression_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55eaad9ad788]
[strallc:3180567] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fbe262211cb]
[strallc:3180567] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fbe26227183]
[strallc:3180567] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fbe26229093]
[strallc:3180567] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fbe26229c57]
[strallc:3180567] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElementUnitTests(main+0x4f)[0x55eaad983e9f]
[strallc:3180567] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fbe25629d90]
[strallc:3180567] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fbe25629e40]
[strallc:3180567] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElementUnitTests(_start+0x25)[0x55eaad983f95]
[strallc:3180567] *** End of error message ***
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
"runElementUnitTests" end time: Oct 31 09:35 MDT
"runElementUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

11/31 Testing: runPlatoMathTypesUnitTests
11/31 Test: runPlatoMathTypesUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/PlatoMathTypesUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runPlatoMathTypesUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.61e-06)

Running unit tests ...

0. PlatoMathTypesTests_Matrix_UnitTest ... [Passed] (0.000418 sec)
1. PlatoMathTypesTests_Math_UnitTest ... [Passed] (0.000101 sec)
2. PlatoMathTypesTests_Eigen_UnitTest ... [Passed] (4.11e-05 sec)
3. PlatoMathTypesTests_trace_UnitTest ... [Passed] (1e-05 sec)

Total Time: 0.000683 sec

Summary: total = 4, run = 4, passed = 4, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runPlatoMathTypesUnitTests" end time: Oct 31 09:35 MDT
"runPlatoMathTypesUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

12/31 Testing: runTensorNormUnitTests
12/31 Test: runTensorNormUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/TensorNormUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runTensorNormUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.62e-06)

Running unit tests ...

0. TensorNormTests_VonMisesPNormDefaultVolumeScaling_UnitTest ... [Passed] (0.000256 sec)
1. TensorNormTests_VonMisesPNormSpecifiedVolumeScaling_UnitTest ... [Passed] (8.85e-05 sec)
2. TensorNormTests_VonMisesPNormNoVolumeScaling_UnitTest ... [Passed] (6.9e-05 sec)

Total Time: 0.000516 sec

Summary: total = 3, run = 3, passed = 3, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.17 sec
----------------------------------------------------------
Test Passed.
"runTensorNormUnitTests" end time: Oct 31 09:35 MDT
"runTensorNormUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

13/31 Testing: runCrsMatrixUtilsUnitTests
13/31 Test: runCrsMatrixUtilsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/CrsMatrixUtilsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runCrsMatrixUtilsUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.48e-06)

Running unit tests ...

0. CrsMatrixUtils_SparsityPatternSymmetric_UnitTest ... [Passed] (6.19e-06 sec)
1. CrsMatrixUtils_SparsityPatternSymmetricFull_UnitTest ... [Passed] (2.39e-06 sec)
2. CrsMatrixUtils_SparsityPatternNonsymmetricUpperTri_UnitTest ... [Passed] (1.49e-06 sec)
3. CrsMatrixUtils_SparsityPatternNonsymmetricLowerTri_UnitTest ... [Passed] (1.54e-06 sec)
4. CrsMatrixUtils_SparsityPatternHash_UnitTest ... [Passed] (8.98e-06 sec)

Total Time: 0.000124 sec

Summary: total = 5, run = 5, passed = 5, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.23 sec
----------------------------------------------------------
Test Passed.
"runCrsMatrixUtilsUnitTests" end time: Oct 31 09:35 MDT
"runCrsMatrixUtilsUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

14/31 Testing: runThermostaticUnitTests
14/31 Test: runThermostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runThermostaticUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

0. DerivativeTests_MaterialThermalConductionTwoPhaseAlloy_UnitTest ... [Passed] (0.00015 sec)
[strallc:3180591] *** Process received signal ***
[strallc:3180591] Signal: Floating point exception (8)
[strallc:3180591] Signal code: Invalid floating point operation (7)
[strallc:3180591] Failing at address: 0x7f68b5148120
[strallc:3180591] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f68bb642520]
[strallc:3180591] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f68b5148120]
[strallc:3180591] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f68b50c8c1a]
[strallc:3180591] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f68b51683e3]
[strallc:3180591] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f68b4e64a13]
[strallc:3180591] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f68b4f20ce5]
[strallc:3180591] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f68b66f12c3]
[strallc:3180591] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f68b66fa7f9]
[strallc:3180591] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f68b669b628]
[strallc:3180591] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f68b669ec2d]
[strallc:3180591] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f68b669eea9]
[strallc:3180591] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f68bbcafd23]
[strallc:3180591] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f68bc73948f]
[strallc:3180591] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f68bc748d75]
[strallc:3180591] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f68c4fd4da5]
[strallc:3180591] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f68c4fd5285]
[strallc:3180591] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermostaticUnitTests(_ZNK17ThermostaticTests44DerivativeTests_InternalThermalFlux_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x5638d9365c58]
[strallc:3180591] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f68bc7e01cb]
[strallc:3180591] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f68bc7e6183]
[strallc:3180591] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f68bc7e8093]
[strallc:3180591] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f68bc7e8c57]
[strallc:3180591] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermostaticUnitTests(main+0x4f)[0x5638d93551ef]
[strallc:3180591] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f68bb629d90]
[strallc:3180591] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f68bb629e40]
[strallc:3180591] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermostaticUnitTests(_start+0x25)[0x5638d93552e5]
[strallc:3180591] *** End of error message ***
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
"runThermostaticUnitTests" end time: Oct 31 09:35 MDT
"runThermostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

15/31 Testing: runElastostaticUnitTests
15/31 Test: runElastostaticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runElastostaticUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.71e-06)

Running unit tests ...

[strallc:3180597] *** Process received signal ***
[strallc:3180597] Signal: Floating point exception (8)
[strallc:3180597] Signal code: Invalid floating point operation (7)
[strallc:3180597] Failing at address: 0x7f86aa948120
[strallc:3180597] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f86b0e42520]
[strallc:3180597] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f86aa948120]
[strallc:3180597] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f86aa8c8c1a]
[strallc:3180597] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f86aa9683e3]
[strallc:3180597] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f86aa664a13]
[strallc:3180597] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f86aa720ce5]
[strallc:3180597] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f86abef12c3]
[strallc:3180597] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f86abefa7f9]
[strallc:3180597] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f86abe9b628]
[strallc:3180597] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f86abe9ec2d]
[strallc:3180597] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f86abe9eea9]
[strallc:3180597] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f86b1596d23]
[strallc:3180597] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f86b1f4048f]
[strallc:3180597] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f86b1f4fd75]
[strallc:3180597] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f86ba899da5]
[strallc:3180597] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f86ba89a285]
[strallc:3180597] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticUnitTests(_ZNK17ElastostaticTests48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x559396f3d323]
[strallc:3180597] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f86ba73f1cb]
[strallc:3180597] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f86ba745183]
[strallc:3180597] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f86ba747093]
[strallc:3180597] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f86ba747c57]
[strallc:3180597] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticUnitTests(main+0x4f)[0x559396f2d11f]
[strallc:3180597] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f86b0e29d90]
[strallc:3180597] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f86b0e29e40]
[strallc:3180597] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticUnitTests(_start+0x25)[0x559396f2d215]
[strallc:3180597] *** End of error message ***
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
"runElastostaticUnitTests" end time: Oct 31 09:35 MDT
"runElastostaticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

16/31 Testing: runElastic_Tet10UnitTests
16/31 Test: runElastic_Tet10UnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/Elastic_Tet10UnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runElastic_Tet10UnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.64e-06)

Running unit tests ...

[strallc:3180603] *** Process received signal ***
[strallc:3180603] Signal: Floating point exception (8)
[strallc:3180603] Signal code: Invalid floating point operation (7)
[strallc:3180603] Failing at address: 0x7fd0f5748120
[strallc:3180603] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fd0fbc42520]
[strallc:3180603] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fd0f5748120]
[strallc:3180603] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fd0f56c8c1a]
[strallc:3180603] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fd0f57683e3]
[strallc:3180603] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fd0f5464a13]
[strallc:3180603] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fd0f5520ce5]
[strallc:3180603] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fd0f6cf12c3]
[strallc:3180603] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fd0f6cfa7f9]
[strallc:3180603] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fd0f6c9b628]
[strallc:3180603] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fd0f6c9ec2d]
[strallc:3180603] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fd0f6c9eea9]
[strallc:3180603] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7fd0fc796d23]
[strallc:3180603] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fd1056af48f]
[strallc:3180603] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fd1056bed75]
[strallc:3180603] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fd10578eda5]
[strallc:3180603] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fd10578f285]
[strallc:3180603] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/Elastic_Tet10UnitTests(_ZNK48DerivativeTests_InternalElasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xe3)[0x55f9b20be2b3]
[strallc:3180603] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fd10575b1cb]
[strallc:3180603] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fd105761183]
[strallc:3180603] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fd105763093]
[strallc:3180603] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fd105763c57]
[strallc:3180603] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/Elastic_Tet10UnitTests(main+0x4f)[0x55f9b20a995f]
[strallc:3180603] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fd0fbc29d90]
[strallc:3180603] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fd0fbc29e40]
[strallc:3180603] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/Elastic_Tet10UnitTests(_start+0x25)[0x55f9b20a9a55]
[strallc:3180603] *** End of error message ***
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
"runElastic_Tet10UnitTests" end time: Oct 31 09:35 MDT
"runElastic_Tet10UnitTests" time elapsed: 00:00:02
----------------------------------------------------------

17/31 Testing: runThermoelasticUnitTests
17/31 Test: runThermoelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runThermoelasticUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.26e-06)

Running unit tests ...

[strallc:3180610] *** Process received signal ***
[strallc:3180610] Signal: Floating point exception (8)
[strallc:3180610] Signal code: Invalid floating point operation (7)
[strallc:3180610] Failing at address: 0x7f6313148120
[strallc:3180610] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f6319642520]
[strallc:3180610] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f6313148120]
[strallc:3180610] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f63130c8c1a]
[strallc:3180610] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f63131683e3]
[strallc:3180610] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f6312e64a13]
[strallc:3180610] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f6312f20ce5]
[strallc:3180610] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f63146f12c3]
[strallc:3180610] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f63146fa7f9]
[strallc:3180610] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f631469b628]
[strallc:3180610] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f631469ec2d]
[strallc:3180610] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f631469eea9]
[strallc:3180610] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f631a196d23]
[strallc:3180610] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f632309f48f]
[strallc:3180610] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f63230aed75]
[strallc:3180610] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f632317c540]
[strallc:3180610] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelasticUnitTests(_ZNK56PlatoAnalyzeUnitTests_VolAvgStressPNormAxial_3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x89)[0x56109e146c89]
[strallc:3180610] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f632314b1cb]
[strallc:3180610] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f6323151183]
[strallc:3180610] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f6323153093]
[strallc:3180610] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f6323153c57]
[strallc:3180610] [20] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelasticUnitTests(main+0x4f)[0x56109e14390f]
[strallc:3180610] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f6319629d90]
[strallc:3180610] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f6319629e40]
[strallc:3180610] [23] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelasticUnitTests(_start+0x25)[0x56109e143a05]
[strallc:3180610] *** End of error message ***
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
"runThermoelasticUnitTests" end time: Oct 31 09:35 MDT
"runThermoelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

18/31 Testing: runAugLagStressUnitTests
18/31 Test: runAugLagStressUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runAugLagStressUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.37e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLag_Eigenvalue1D_UnitTest ... [Passed] (5.34e-05 sec)
1. PlatoAnalyzeUnitTests_AugLag_Eigenvalue2D_UnitTest ... [Passed] (2.54e-05 sec)
2. PlatoAnalyzeUnitTests_AugLag_Eigenvalue3D_UnitTest ... [Passed] (3.21e-05 sec)
[strallc:3180616] *** Process received signal ***
[strallc:3180616] Signal: Floating point exception (8)
[strallc:3180616] Signal code: Invalid floating point operation (7)
[strallc:3180616] Failing at address: 0x7ffb2d348120
[strallc:3180616] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffb33442520]
[strallc:3180616] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffb2d348120]
[strallc:3180616] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffb2d2c8c1a]
[strallc:3180616] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffb2d3683e3]
[strallc:3180616] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffb2d064a13]
[strallc:3180616] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffb2d120ce5]
[strallc:3180616] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffb2e4f12c3]
[strallc:3180616] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffb2e4fa7f9]
[strallc:3180616] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffb2e49b628]
[strallc:3180616] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffb2e49ec2d]
[strallc:3180616] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffb2e49eea9]
[strallc:3180616] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffb33b96d23]
[strallc:3180616] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffb34c5148f]
[strallc:3180616] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffb34c60d75]
[strallc:3180616] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ffb3d4f5da5]
[strallc:3180616] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffb3d4f6285]
[strallc:3180616] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressUnitTests(_ZNK16AugLagStressTest63PlatoAnalyzeUnitTests_AugLagQuadratic_EvaluateVonMises_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x561ff7b53138]
[strallc:3180616] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffb34cb91cb]
[strallc:3180616] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffb34cbf183]
[strallc:3180616] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffb34cc1093]
[strallc:3180616] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffb34cc1c57]
[strallc:3180616] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressUnitTests(main+0x4f)[0x561ff7b4979f]
[strallc:3180616] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffb33429d90]
[strallc:3180616] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffb33429e40]
[strallc:3180616] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressUnitTests(_start+0x25)[0x561ff7b49895]
[strallc:3180616] *** End of error message ***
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
"runAugLagStressUnitTests" end time: Oct 31 09:35 MDT
"runAugLagStressUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

19/31 Testing: runElectrostaticsUnitTests
19/31 Test: runElectrostaticsUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectrostaticsUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runElectrostaticsUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.13e-06)

Running unit tests ...

[strallc:3180622] *** Process received signal ***
[strallc:3180622] Signal: Floating point exception (8)
[strallc:3180622] Signal code: Invalid floating point operation (7)
[strallc:3180622] Failing at address: 0x7f3fcaf48120
[strallc:3180622] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3fd1442520]
[strallc:3180622] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3fcaf48120]
[strallc:3180622] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3fcaec8c1a]
[strallc:3180622] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3fcaf683e3]
[strallc:3180622] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3fcac64a13]
[strallc:3180622] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3fcad20ce5]
[strallc:3180622] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3fcc4f12c3]
[strallc:3180622] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3fcc4fa7f9]
[strallc:3180622] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3fcc49b628]
[strallc:3180622] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3fcc49ec2d]
[strallc:3180622] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3fcc49eea9]
[strallc:3180622] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3fd1f96d23]
[strallc:3180622] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3fdae9548f]
[strallc:3180622] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3fdaea4d75]
[strallc:3180622] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f3fdaf74da5]
[strallc:3180622] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f3fdaf75285]
[strallc:3180622] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectrostaticsUnitTests(_ZNK18ElectrostaticsTest68PlatoAnalyzeUnitTests_CurrentDensityEvaluator_TwoPhaseAlloy_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x55db662bc748]
[strallc:3180622] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3fdaf411cb]
[strallc:3180622] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3fdaf47183]
[strallc:3180622] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3fdaf49093]
[strallc:3180622] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3fdaf49c57]
[strallc:3180622] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectrostaticsUnitTests(main+0x4f)[0x55db662b790f]
[strallc:3180622] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3fd1429d90]
[strallc:3180622] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3fd1429e40]
[strallc:3180622] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectrostaticsUnitTests(_start+0x25)[0x55db662b7a05]
[strallc:3180622] *** End of error message ***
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
"runElectrostaticsUnitTests" end time: Oct 31 09:35 MDT
"runElectrostaticsUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

20/31 Testing: runElectroelasticUnitTests
20/31 Test: runElectroelasticUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroelasticUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runElectroelasticUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 1.29e-06)

Running unit tests ...

[strallc:3180628] *** Process received signal ***
[strallc:3180628] Signal: Floating point exception (8)
[strallc:3180628] Signal code: Invalid floating point operation (7)
[strallc:3180628] Failing at address: 0x7f292d148120
[strallc:3180628] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f2933642520]
[strallc:3180628] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f292d148120]
[strallc:3180628] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f292d0c8c1a]
[strallc:3180628] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f292d1683e3]
[strallc:3180628] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f292ce64a13]
[strallc:3180628] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f292cf20ce5]
[strallc:3180628] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f292e6f12c3]
[strallc:3180628] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f292e6fa7f9]
[strallc:3180628] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f292e69b628]
[strallc:3180628] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f292e69ec2d]
[strallc:3180628] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f292e69eea9]
[strallc:3180628] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f2934173d23]
[strallc:3180628] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f29341e848f]
[strallc:3180628] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f29341f7d75]
[strallc:3180628] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f293d118da5]
[strallc:3180628] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f293d119285]
[strallc:3180628] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroelasticUnitTests(_ZNK59ElectroelasticTests_InternalElectroelasticEnergy3D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xc3)[0x55d100b6fed3]
[strallc:3180628] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f293d0e51cb]
[strallc:3180628] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f293d0eb183]
[strallc:3180628] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f293d0ed093]
[strallc:3180628] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f293d0edc57]
[strallc:3180628] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroelasticUnitTests(main+0x4f)[0x55d100b6df5f]
[strallc:3180628] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f2933629d90]
[strallc:3180628] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f2933629e40]
[strallc:3180628] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElectroelasticUnitTests(_start+0x25)[0x55d100b6e055]
[strallc:3180628] *** End of error message ***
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
"runElectroelasticUnitTests" end time: Oct 31 09:35 MDT
"runElectroelasticUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

21/31 Testing: runSolutionFunctionUnitTests
21/31 Test: runSolutionFunctionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolutionFunctionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runSolutionFunctionUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.06e-06)

Running unit tests ...

[strallc:3180634] *** Process received signal ***
[strallc:3180634] Signal: Floating point exception (8)
[strallc:3180634] Signal code: Invalid floating point operation (7)
[strallc:3180634] Failing at address: 0x7f3cae148120
[strallc:3180634] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f3cb4642520]
[strallc:3180634] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f3cae148120]
[strallc:3180634] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f3cae0c8c1a]
[strallc:3180634] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f3cae1683e3]
[strallc:3180634] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f3cade64a13]
[strallc:3180634] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f3cadf20ce5]
[strallc:3180634] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f3caf6f12c3]
[strallc:3180634] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f3caf6fa7f9]
[strallc:3180634] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f3caf69b628]
[strallc:3180634] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f3caf69ec2d]
[strallc:3180634] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f3caf69eea9]
[strallc:3180634] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f3cb4cafd23]
[strallc:3180634] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f3cb573448f]
[strallc:3180634] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f3cb5743d75]
[strallc:3180634] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEdididi+0x160)[0x7f3cbdfc2540]
[strallc:3180634] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolutionFunctionUnitTests(_ZNK35DerivativeTests_Solution2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x92)[0x56090ebea562]
[strallc:3180634] [16] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f3cb57e01cb]
[strallc:3180634] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f3cb57e6183]
[strallc:3180634] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f3cb57e8093]
[strallc:3180634] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f3cb57e8c57]
[strallc:3180634] [20] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolutionFunctionUnitTests(main+0x4f)[0x56090ebe884f]
[strallc:3180634] [21] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f3cb4629d90]
[strallc:3180634] [22] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f3cb4629e40]
[strallc:3180634] [23] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolutionFunctionUnitTests(_start+0x25)[0x56090ebe8945]
[strallc:3180634] *** End of error message ***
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
"runSolutionFunctionUnitTests" end time: Oct 31 09:35 MDT
"runSolutionFunctionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

22/31 Testing: runSolverInterfaceUnitTests
22/31 Test: runSolverInterfaceUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolverInterfaceUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runSolverInterfaceUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.55e-06)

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
             time for numeric factorization:                    0.000044 s
             total time spent:                                  0.000073 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

TachoSolver: Release
====================
[Passed] (0.000528 sec)
1. PlatoAnalyzeUnitTests_TachoSolver_AsymmetricSparsityPatternThrows_UnitTest ... TachoSolver: Release
====================
[Passed] (0.000158 sec)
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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.000153 sec)
[strallc:3180640] *** Process received signal ***
[strallc:3180640] Signal: Floating point exception (8)
[strallc:3180640] Signal code: Invalid floating point operation (7)
[strallc:3180640] Failing at address: 0x7f049b948120
[strallc:3180640] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f04a1642520]
[strallc:3180640] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f049b948120]
[strallc:3180640] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f049b8c8c1a]
[strallc:3180640] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f049b9683e3]
[strallc:3180640] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f049b664a13]
[strallc:3180640] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f049b720ce5]
[strallc:3180640] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f049caf12c3]
[strallc:3180640] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f049cafa7f9]
[strallc:3180640] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f049ca9b628]
[strallc:3180640] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f049ca9ec2d]
[strallc:3180640] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f049ca9eea9]
[strallc:3180640] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f04a2715d23]
[strallc:3180640] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f04a278a48f]
[strallc:3180640] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f04a2799d75]
[strallc:3180640] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f04abd24da5]
[strallc:3180640] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f04abd25285]
[strallc:3180640] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolverInterfaceUnitTests(_ZNK52SolverInterfaceTests_MatrixConversionEpetra_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x86)[0x5645ddd17b56]
[strallc:3180640] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f04abcf11cb]
[strallc:3180640] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f04abcf7183]
[strallc:3180640] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f04abcf9093]
[strallc:3180640] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f04abcf9c57]
[strallc:3180640] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolverInterfaceUnitTests(main+0x4f)[0x5645ddd09fff]
[strallc:3180640] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f04a1629d90]
[strallc:3180640] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f04a1629e40]
[strallc:3180640] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/SolverInterfaceUnitTests(_start+0x25)[0x5645ddd0a0f5]
[strallc:3180640] *** End of error message ***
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
"runSolverInterfaceUnitTests" end time: Oct 31 09:35 MDT
"runSolverInterfaceUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

23/31 Testing: runAugLagStressCriterionUnitTests
23/31 Test: runAugLagStressCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runAugLagStressCriterionUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.8e-06)

Running unit tests ...

0. PlatoAnalyzeUnitTests_AugLagDataMng_ParseDefaults_UnitTest ... [Passed] (0.000481 sec)
1. PlatoAnalyzeUnitTests_AugLagDataMng_ParseInputs_UnitTest ... [Passed] (7.26e-05 sec)
2. PlatoAnalyzeUnitTests_AugLagDataMng_AllocateContainers_UnitTest ... [Passed] (0.000101 sec)
3. PlatoAnalyzeUnitTests_AugLagDataMng_Initialize_UnitTest ... [Passed] (4.35e-05 sec)
4. PlatoAnalyzeUnitTests_AugLagDataMng_UpdateLagrangeMultipliers_UnitTest ... [Passed] (2.5e-05 sec)
5. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_1_UnitTest ... [Passed] (2.22e-05 sec)
6. PlatoAnalyzeUnitTests_AugLagDataMng_UpdatePenaltyValues_2_UnitTest ... [Passed] (2.1e-05 sec)
[strallc:3180646] *** Process received signal ***
[strallc:3180646] Signal: Floating point exception (8)
[strallc:3180646] Signal code: Invalid floating point operation (7)
[strallc:3180646] Failing at address: 0x7ffb9dd48120
[strallc:3180646] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7ffba3e42520]
[strallc:3180646] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7ffb9dd48120]
[strallc:3180646] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7ffb9dcc8c1a]
[strallc:3180646] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7ffb9dd683e3]
[strallc:3180646] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7ffb9da64a13]
[strallc:3180646] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7ffb9db20ce5]
[strallc:3180646] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7ffb9eef12c3]
[strallc:3180646] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7ffb9eefa7f9]
[strallc:3180646] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7ffb9ee9b628]
[strallc:3180646] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7ffb9ee9ec2d]
[strallc:3180646] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7ffb9ee9eea9]
[strallc:3180646] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7ffba4996d23]
[strallc:3180646] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7ffbade9a48f]
[strallc:3180646] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7ffbadea9d75]
[strallc:3180646] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7ffbadf79da5]
[strallc:3180646] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7ffbadf7a285]
[strallc:3180646] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressCriterionUnitTests(_ZNK25AugLagStressCriterionTest78PlatoAnalyzeUnitTests_StrengthConstraintCriterion_Evaluate_VonMises2D_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x560a3a0f6c98]
[strallc:3180646] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7ffbadf461cb]
[strallc:3180646] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7ffbadf4c183]
[strallc:3180646] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7ffbadf4e093]
[strallc:3180646] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7ffbadf4ec57]
[strallc:3180646] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressCriterionUnitTests(main+0x4f)[0x560a3a0ede1f]
[strallc:3180646] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7ffba3e29d90]
[strallc:3180646] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7ffba3e29e40]
[strallc:3180646] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/AugLagStressCriterionUnitTests(_start+0x25)[0x560a3a0edf15]
[strallc:3180646] *** End of error message ***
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
"runAugLagStressCriterionUnitTests" end time: Oct 31 09:35 MDT
"runAugLagStressCriterionUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

24/31 Testing: runMultipointConstraintUnitTests
24/31 Test: runMultipointConstraintUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/MultipointConstraintUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runMultipointConstraintUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.6e-06)

Running unit tests ...

[strallc:3180652] *** Process received signal ***
[strallc:3180652] Signal: Floating point exception (8)
[strallc:3180652] Signal code: Invalid floating point operation (7)
[strallc:3180652] Failing at address: 0x7f1f3e748120
[strallc:3180652] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f1f44842520]
[strallc:3180652] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f1f3e748120]
[strallc:3180652] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f1f3e6c8c1a]
[strallc:3180652] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f1f3e7683e3]
[strallc:3180652] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f1f3e464a13]
[strallc:3180652] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f1f3e520ce5]
[strallc:3180652] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f1f3f8f12c3]
[strallc:3180652] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f1f3f8fa7f9]
[strallc:3180652] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f1f3f89b628]
[strallc:3180652] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f1f3f89ec2d]
[strallc:3180652] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f1f3f89eea9]
[strallc:3180652] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f1f45926d23]
[strallc:3180652] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f1f4603248f]
[strallc:3180652] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f1f46041d75]
[strallc:3180652] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f1f4e902da5]
[strallc:3180652] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f1f4e903285]
[strallc:3180652] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/MultipointConstraintUnitTests(_ZNK55MultipointConstraintTests_BuildCondensedSystem_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0xcf)[0x55b53041f80f]
[strallc:3180652] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f1f459e01cb]
[strallc:3180652] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f1f459e6183]
[strallc:3180652] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f1f459e8093]
[strallc:3180652] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f1f459e8c57]
[strallc:3180652] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/MultipointConstraintUnitTests(main+0x4f)[0x55b53041bd5f]
[strallc:3180652] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f1f44829d90]
[strallc:3180652] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f1f44829e40]
[strallc:3180652] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/MultipointConstraintUnitTests(_start+0x25)[0x55b53041be55]
[strallc:3180652] *** End of error message ***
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
"runMultipointConstraintUnitTests" end time: Oct 31 09:35 MDT
"runMultipointConstraintUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

25/31 Testing: runVolumeAverageCriterionUnitTests
25/31 Test: runVolumeAverageCriterionUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/VolumeAverageCriterionUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runVolumeAverageCriterionUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 4.33e-06)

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
             time for numeric factorization:                    0.000048 s
             total time spent:                                  0.000082 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 2.012121e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000007 s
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
[Passed] (0.00721 sec)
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
             time for numeric factorization:                    0.000007 s
             total time spent:                                  0.000012 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000005 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.00407 sec)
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
             time for numeric factorization:                    0.000061 s
             total time spent:                                  0.000068 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.576628e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000008 s
             time for numeric factorization:                    0.000057 s
             total time spent:                                  0.000065 s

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
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000063 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001470e-01	Residual norm: 2.918039e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e-01	Residual norm: 1.569136e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000063 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e-01	Residual norm: 1.400581e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001013e-01	Residual norm: 2.984357e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e-01	Residual norm: 1.694600e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000062 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e-01	Residual norm: 1.237166e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001888e-01	Residual norm: 2.859209e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e-01	Residual norm: 1.722538e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e-01	Residual norm: 2.846246e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e-01	Residual norm: 1.495105e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000062 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e-01	Residual norm: 1.362815e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e-01	Residual norm: 2.839779e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e-01	Residual norm: 2.050039e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000055 s
             total time spent:                                  0.000062 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000005 s
             total time spent:                                  0.000006 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001930e-01	Residual norm: 2.853371e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e-01	Residual norm: 1.570089e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000056 s
             total time spent:                                  0.000062 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e-01	Residual norm: 1.388810e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e-01	Residual norm: 1.187868e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000057 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e-01	Residual norm: 1.826046e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.113703e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.769106e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000057 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e-01	Residual norm: 1.659939e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001936e-01	Residual norm: 2.852593e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e-01	Residual norm: 1.185438e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852729e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.564168e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852716e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.697381e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852736e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 2.234850e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000057 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.653340e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852723e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.697644e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.420276e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000057 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.823684e-13

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000057 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001935e-01	Residual norm: 2.852721e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e-01	Residual norm: 1.595816e-13

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     8.76490047e+00     8.76490047e+00     3.71791486e-12
1.00000000e-02     8.76490047e+00     8.76490047e+00     6.51922960e-13
1.00000000e-03     8.76490047e+00     8.76490047e+00     1.03028697e-11
1.00000000e-04     8.76490047e+00     8.76490047e+00     5.76712011e-11
1.00000000e-05     8.76490047e+00     8.76490047e+00     5.04842390e-10
1.00000000e-06     8.76490047e+00     8.76490047e+00     3.40314443e-09
TachoSolver: Release
====================
[Passed] (0.0249 sec)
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
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 4.156922e-01	Residual norm: 8.281734e+02

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 4.156922e-01	Residual norm: 2.012121e-13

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
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.00387 sec)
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
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 0	Increment norm: 5.656854e-01	Residual norm: 5.656854e-01

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 5.656854e-01	Residual norm: 2.034924e-14

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000004 s
             time for numeric factorization:                    0.000006 s
             total time spent:                                  0.000010 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000001 s
             total time spent:                                  0.000002 s

TachoSolver: Release
====================
[Passed] (0.00382 sec)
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
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000050 s
             total time spent:                                  0.000056 s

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

 Cycle: 1.000000e+00	Increment: 1.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.977042e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001470e+00	Residual norm: 1.160929e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000058 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002407e+00	Residual norm: 1.265998e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000059 s
             total time spent:                                  0.000065 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001013e+00	Residual norm: 2.204685e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002887e+00	Residual norm: 1.209610e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001888e+00	Residual norm: 1.493225e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001982e+00	Residual norm: 2.846246e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001982e+00	Residual norm: 1.692602e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001841e+00	Residual norm: 1.727943e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.002029e+00	Residual norm: 2.839779e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.002029e+00	Residual norm: 2.140070e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001930e+00	Residual norm: 1.759422e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001940e+00	Residual norm: 2.852074e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001940e+00	Residual norm: 1.562929e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000060 s

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000001 s
             time for numeric solve:                            0.000004 s
             total time spent:                                  0.000005 s

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 0	Increment norm: 3.001926e+00	Residual norm: 2.854019e+03

 
*** Newton-Raphson Solver Report: Residual norm tolerance satisfied ***

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001926e+00	Residual norm: 1.801805e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001944e+00	Residual norm: 1.627816e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000068 s
             total time spent:                                  0.000074 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.314602e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.635489e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001934e+00	Residual norm: 1.159910e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001936e+00	Residual norm: 1.493813e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.720080e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.005061e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.466948e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.492774e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000007 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.675023e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.361806e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000052 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 2.085003e-12

TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000006 s
             time for numeric factorization:                    0.000053 s
             total time spent:                                  0.000059 s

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

 Cycle: 1.000000e+00	Increment: 0.000000e+00	N-R Itr: 1	Increment norm: 3.001935e+00	Residual norm: 1.644944e-12

        
Step Size          Grad'*Step         FD Approx          abs(Error)
1.00000000e-01     2.24863477e+00     2.24863477e+00     8.50874926e-13
1.00000000e-02     2.24863477e+00     2.24863477e+00     1.40643053e-12
1.00000000e-03     2.24863477e+00     2.24863477e+00     1.70676806e-11
1.00000000e-04     2.24863477e+00     2.24863477e+00     2.73218781e-10
1.00000000e-05     2.24863477e+00     2.24863477e+00     1.48685464e-09
1.00000000e-06     2.24863477e+00     2.24863479e+00     2.09527653e-08
TachoSolver: Release
====================
[Passed] (0.0186 sec)

Total Time: 0.0626 sec

Summary: total = 6, run = 6, passed = 6, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.30 sec
----------------------------------------------------------
Test Passed.
"runVolumeAverageCriterionUnitTests" end time: Oct 31 09:35 MDT
"runVolumeAverageCriterionUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

26/31 Testing: runElastostaticTotalLagrangianUnitTests
26/31 Test: runElastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runElastostaticTotalLagrangianUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.47e-06)

Running unit tests ...

0. ElastostaticTotalLagrangianTests_ComputeDeviatoricStressTensor_UnitTest ... [Passed] (6.3e-05 sec)
1. ElastostaticTotalLagrangianTests_ApplyCauchyStressTransformation_UnitTest ... [Passed] (2.3e-05 sec)
[strallc:3180664] *** Process received signal ***
[strallc:3180664] Signal: Floating point exception (8)
[strallc:3180664] Signal code: Invalid floating point operation (7)
[strallc:3180664] Failing at address: 0x7fafa1f48120
[strallc:3180664] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fafa8442520]
[strallc:3180664] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fafa1f48120]
[strallc:3180664] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fafa1ec8c1a]
[strallc:3180664] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fafa1f683e3]
[strallc:3180664] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fafa1c64a13]
[strallc:3180664] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fafa1d20ce5]
[strallc:3180664] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fafa34f12c3]
[strallc:3180664] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fafa34fa7f9]
[strallc:3180664] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fafa349b628]
[strallc:3180664] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fafa349ec2d]
[strallc:3180664] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fafa349eea9]
[strallc:3180664] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7fafa8b96d23]
[strallc:3180664] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fafa954048f]
[strallc:3180664] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fafa954fd75]
[strallc:3180664] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fafb1e7bda5]
[strallc:3180664] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fafb1e7c285]
[strallc:3180664] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticTotalLagrangianUnitTests(_ZNK32ElastostaticTotalLagrangianTests82ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x8b)[0x56155a3d774b]
[strallc:3180664] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fafb1d211cb]
[strallc:3180664] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fafb1d27183]
[strallc:3180664] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fafb1d29093]
[strallc:3180664] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fafb1d29c57]
[strallc:3180664] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticTotalLagrangianUnitTests(main+0x4f)[0x56155a3c729f]
[strallc:3180664] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fafa8429d90]
[strallc:3180664] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fafa8429e40]
[strallc:3180664] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ElastostaticTotalLagrangianUnitTests(_start+0x25)[0x56155a3c7395]
[strallc:3180664] *** End of error message ***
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
"runElastostaticTotalLagrangianUnitTests" end time: Oct 31 09:35 MDT
"runElastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

27/31 Testing: runThermoelastostaticTotalLagrangianUnitTests
27/31 Test: runThermoelastostaticTotalLagrangianUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runThermoelastostaticTotalLagrangianUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.21e-06)

Running unit tests ...

[strallc:3180670] *** Process received signal ***
[strallc:3180670] Signal: Floating point exception (8)
[strallc:3180670] Signal code: Invalid floating point operation (7)
[strallc:3180670] Failing at address: 0x7f9c71748120
[strallc:3180670] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7f9c77c42520]
[strallc:3180670] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7f9c71748120]
[strallc:3180670] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7f9c716c8c1a]
[strallc:3180670] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7f9c717683e3]
[strallc:3180670] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7f9c71464a13]
[strallc:3180670] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7f9c71520ce5]
[strallc:3180670] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7f9c72cf12c3]
[strallc:3180670] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7f9c72cfa7f9]
[strallc:3180670] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7f9c72c9b628]
[strallc:3180670] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7f9c72c9ec2d]
[strallc:3180670] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7f9c72c9eea9]
[strallc:3180670] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7f9c78d34d23]
[strallc:3180670] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7f9c78da948f]
[strallc:3180670] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7f9c78db8d75]
[strallc:3180670] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7f9c816f4da5]
[strallc:3180670] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7f9c816f5285]
[strallc:3180670] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_ZNK38ThermoelastostaticTotalLagrangianTests92ElastostaticTotalLagrangianTests_Nonlinear_LocalMeasureThermoMechVonMises_PureShear_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x98)[0x555a10c3a888]
[strallc:3180670] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7f9c78eb91cb]
[strallc:3180670] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7f9c78ebf183]
[strallc:3180670] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7f9c78ec1093]
[strallc:3180670] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7f9c78ec1c57]
[strallc:3180670] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(main+0x4f)[0x555a10c1caef]
[strallc:3180670] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7f9c77c29d90]
[strallc:3180670] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7f9c77c29e40]
[strallc:3180670] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/ThermoelastostaticTotalLagrangianUnitTests(_start+0x25)[0x555a10c1cbe5]
[strallc:3180670] *** End of error message ***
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
"runThermoelastostaticTotalLagrangianUnitTests" end time: Oct 31 09:35 MDT
"runThermoelastostaticTotalLagrangianUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

28/31 Testing: runHelmholtzFilterUnitTests
28/31 Test: runHelmholtzFilterUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/HelmholtzFilterUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runHelmholtzFilterUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 2.74e-06)

Running unit tests ...

[strallc:3180676] *** Process received signal ***
[strallc:3180676] Signal: Floating point exception (8)
[strallc:3180676] Signal code: Invalid floating point operation (7)
[strallc:3180676] Failing at address: 0x7fb3fa948120
[strallc:3180676] [ 0] /lib/x86_64-linux-gnu/libc.so.6(+0x42520)[0x7fb400a42520]
[strallc:3180676] [ 1] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T__init_native_float_types+0xbd0)[0x7fb3fa948120]
[strallc:3180676] [ 2] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5T_init+0x4a)[0x7fb3fa8c8c1a]
[strallc:3180676] [ 3] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5VL_init_phase2+0x143)[0x7fb3fa9683e3]
[strallc:3180676] [ 4] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5_init_library+0x2f3)[0x7fb3fa664a13]
[strallc:3180676] [ 5] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/hdf5-1.14.3-tfj5hb3mbivuktsa6jtyg5g5bcjnjplu/lib/libhdf5.so.310(H5Eset_auto2+0x105)[0x7fb3fa720ce5]
[strallc:3180676] [ 6] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc4_hdf5_initialize+0x13)[0x7fb3fbaf12c3]
[strallc:3180676] [ 7] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_HDF5_initialize+0x39)[0x7fb3fbafa7f9]
[strallc:3180676] [ 8] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc_initialize+0x68)[0x7fb3fba9b628]
[strallc:3180676] [ 9] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(NC_create+0xbd)[0x7fb3fba9ec2d]
[strallc:3180676] [10] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/netcdf-c-4.9.2-lfvni5fhrxaduhyidm5lh4nc73d266fc/lib/libnetcdf.so.19(nc__create+0x19)[0x7fb3fba9eea9]
[strallc:3180676] [11] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libexodus.so.14(ex_create_int+0x83)[0x7fb401596d23]
[strallc:3180676] [12] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG9writeMeshERNS_8MeshDataERKNS_8MeshSpecE+0x7f)[0x7fb40228248f]
[strallc:3180676] [13] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/libBamGlib.so(_ZN4BamG8generateERKNS_8MeshSpecE+0x485)[0x7fb402291d75]
[strallc:3180676] [14] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers22get_box_mesh_with_specERKNSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS8_+0x125)[0x7fb40abbeda5]
[strallc:3180676] [15] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/util/libAnalyze_UnitTestUtils.so(_ZN5Plato11TestHelpers12get_box_meshENSt7__cxx1112basic_stringIcSt11char_traitsIcESaIcEEEiS6_+0x25)[0x7fb40abbf285]
[strallc:3180676] [16] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/HelmholtzFilterUnitTests(_ZNK53HelmholtzFilterTests_LengthScaleKeywordError_UnitTest15runUnitTestImplERN7Teuchos18basic_FancyOStreamIcSt11char_traitsIcEEERb+0x73)[0x55ff3460f033]
[strallc:3180676] [17] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZNK7Teuchos12UnitTestBase11runUnitTestERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x3b)[0x7fb40ab8b1cb]
[strallc:3180676] [18] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository15runUnitTestImplERKNS_12UnitTestBaseERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x73)[0x7fb40ab91183]
[strallc:3180676] [19] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository12runUnitTestsERNS_18basic_FancyOStreamIcSt11char_traitsIcEEE+0x1873)[0x7fb40ab93093]
[strallc:3180676] [20] /projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/trilinos-14.0.0-6selwoia5z3efkaog4gne6sm35tefg4g/lib/libteuchoscore.so.14(_ZN7Teuchos18UnitTestRepository20runUnitTestsFromMainEiPPc+0x77)[0x7fb40ab93c57]
[strallc:3180676] [21] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/HelmholtzFilterUnitTests(main+0x4f)[0x55ff34606bef]
[strallc:3180676] [22] /lib/x86_64-linux-gnu/libc.so.6(+0x29d90)[0x7fb400a29d90]
[strallc:3180676] [23] /lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0x80)[0x7fb400a29e40]
[strallc:3180676] [24] /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/HelmholtzFilterUnitTests(_start+0x25)[0x55ff34606ce5]
[strallc:3180676] *** End of error message ***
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
"runHelmholtzFilterUnitTests" end time: Oct 31 09:35 MDT
"runHelmholtzFilterUnitTests" time elapsed: 00:00:02
----------------------------------------------------------

29/31 Testing: runTachoSolverUnitTests
29/31 Test: runTachoSolverUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/TachoSolverUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runTachoSolverUnitTests" start time: Oct 31 09:35 MDT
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

ExternalInterface:: analyze time 3.5315e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 8.06e-06
TachoSolver: Factorize Cholesky
===============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000019 s
             time for numeric factorization:                    0.000051 s
             total time spent:                                  0.000069 s

ExternalInterface:: factorize time 8.5369e-05
TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000005 s
             time for numeric solve:                            0.000003 s
             total time spent:                                  0.000008 s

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

tacho:: solve time (10) = 0.000177322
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

TachoSolver: Solve Cholesky
===========================
Summary: NumericTools (SmallDenseSolve)
=======================================
  Time
             time for extra work e.g.,copy rhs:                 0.000000 s
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.000180312
tacho:: relative error = 4.67673e-16
tacho PASS 
TachoSolver: Release
====================
testing double type (non-symmetric matrix)--------------
TachoSolver: Analyze
====================
  Linear system A
             number of equations:                                      4

  A is a small problem ( < 1024 ) and LAPACK is used

ExternalInterface:: analyze time 1.099e-05
TachoSolver: Initialize
=======================
ExternalInterface:: initialize time 3.565e-06
TachoSolver: Factorize SymLU
============================
Summary: NumericTools (SmallDenseFactorization)
===============================================
  Time
             time for copying A into supernodes:                0.000001 s
             time for numeric factorization:                    0.000054 s
             total time spent:                                  0.000055 s

ExternalInterface:: factorize time 7.2445e-05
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

tacho:: solve time (10) = 0.000180858
tacho:: relative error = 1.59389e-16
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
             time for numeric solve:                            0.000000 s
             total time spent:                                  0.000001 s

tacho:: solve time (10) = 0.00017184
tacho:: relative error = 2.1883e-16
tacho PASS 
TachoSolver: Release
====================
[Passed] (0.0011 sec)

Total Time: 0.00118 sec

Summary: total = 1, run = 1, passed = 1, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.24 sec
----------------------------------------------------------
Test Passed.
"runTachoSolverUnitTests" end time: Oct 31 09:35 MDT
"runTachoSolverUnitTests" time elapsed: 00:00:00
----------------------------------------------------------

30/31 Testing: runMeshMapUnitTests
30/31 Test: runMeshMapUnitTests
Command: "/projects/MFNT_Morph/spack/opt/spack/linux-ubuntu22.04-cascadelake/gcc-11.4.0/openmpi-4.1.6-nsqkkny5tsnhpvfbsynwrg6z2ckmidad/bin/mpirun" "-npernode" "1" "-n" "1" "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/MeshMapUnitTests"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests
"runMeshMapUnitTests" start time: Oct 31 09:35 MDT
Output:
----------------------------------------------------------

***
*** Unit test suite ...
***


Sorting tests by group name then by the order they were added ... (time = 3.07e-06)

Running unit tests ...

0. PlatoTestMeshMap_GetBasis_Tet4_UnitTest ... [Passed] (0.0132 sec)
1. PlatoTestMeshMap_GetBasis_Tet10_UnitTest ... [Passed] (0.00582 sec)
2. PlatoTestMeshMap_GetBasis_Hex8_UnitTest ... [Passed] (0.00277 sec)
3. PlatoTestMeshMap_GetBasis_Quad4_UnitTest ... [Passed] (0.00115 sec)
4. PlatoTestMeshMap_GetBasis_Hex27_UnitTest ... [Passed] (0.00528 sec)
5. PlatoTestMeshMap_SymmetryPlane_UnitTest ... [Passed] (5.84e-05 sec)
6. PlatoTestMeshMap_Translation_UnitTest ... [Passed] (3.88e-05 sec)
7. PlatoTestMeshMap_SymmetryMeshMap_Tet10_UnitTest ... [Passed] (0.00349 sec)
8. PlatoTestMeshMap_SymmetryMeshMap_UnitTest ... [Passed] (0.00349 sec)
9. PlatoTestMeshMap_SymmetryMeshMap_Hex8_UnitTest ... [Passed] (0.00324 sec)
10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

FILE: /projects/MFNT_Morph/analyze/src/Plato_MeshMap.hpp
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
 
11. PlatoTestMeshMap_SymmetryMeshMapWFilter_UnitTest ... [Passed] (0.00374 sec)
12. PlatoTestMeshMap_SymmetryMeshMapWFilter_Hex8_UnitTest ... [Passed] (0.00348 sec)
13. PlatoTestMeshMap_SymmetryMeshMapWFilter_Quad4_UnitTest ... [Passed] (0.00127 sec)
14. PlatoTestMeshMap_SymmetryMeshMapWFilter_Tet4_UnitTest ... [Passed] (0.00362 sec)
15. PlatoTestMeshMap_TransposeMatrix_UnitTest ... [Passed] (0.209 sec)
16. PlatoTestMeshMap_TransposeMatrix_Tet10_UnitTest ... [Passed] (8.02 sec)

The following tests FAILED:
    10. PlatoTestMeshMap_SymmetryMeshMap_Quad4_UnitTest ... 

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

  Process name: [[61875,1],0]
  Exit code:    1
--------------------------------------------------------------------------
<end of output>
Test time =  10.57 sec
----------------------------------------------------------
Test Failed.
"runMeshMapUnitTests" end time: Oct 31 09:36 MDT
"runMeshMapUnitTests" time elapsed: 00:00:10
----------------------------------------------------------

31/31 Testing: BamG_UnitTester
31/31 Test: BamG_UnitTester
Command: "/projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/unittest/BamG_UnitTester"
Directory: /projects/MFNT_Morph/analyze/spack-build-s4uahjj/unit_tests/BamG/unittest
"BamG_UnitTester" start time: Oct 31 09:36 MDT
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
7. PlatoTestBamG_generateCoords_Tri3_2x2_UnitTest ... [Passed] (4e-06 sec)
8. PlatoTestBamG_generateCoords_Bar2_UnitTest ... [Passed] (3e-06 sec)
9. PlatoTestBamG_generateConnectivity_Hex8_UnitTest ... [Passed] (3e-06 sec)
10. PlatoTestBamG_generateConnectivity_Tet4_UnitTest ... [Passed] (8e-06 sec)
11. PlatoTestBamG_generateConnectivity_Quad4_UnitTest ... [Passed] (3e-06 sec)
12. PlatoTestBamG_generateConnectivity_Tri3_UnitTest ... [Passed] (6e-06 sec)
13. PlatoTestBamG_generateConnectivity_Tri3_2x2_UnitTest ... [Passed] (3e-06 sec)
14. PlatoTestBamG_generateConnectivity_Bar2_UnitTest ... [Passed] (2e-06 sec)
15. PlatoTestBamG_getNumNPE_UnitTest ... [Passed] (1.2e-05 sec)
16. PlatoTestBamG_generateNodeSets_Hex8_Tet4_UnitTest ... [Passed] (0.000122 sec)
17. PlatoTestBamG_generateNodeSets_Quad4_Tri3_UnitTest ... [Passed] (3.4e-05 sec)
18. PlatoTestBamG_generateNodeSets_Quad4_Tri3_2x2_UnitTest ... [Passed] (2.7e-05 sec)
19. PlatoTestBamG_generateNodeSets_Bar2_UnitTest ... [Passed] (5e-06 sec)
20. PlatoTestBamG_generateSideSets_Hex8_UnitTest ... [Passed] (3.8e-05 sec)
21. PlatoTestBamG_generateSideSets_Quad4_UnitTest ... [Passed] (1.8e-05 sec)
22. PlatoTestBamG_generateSideSets_Tet4_UnitTest ... [Passed] (4.6e-05 sec)
23. PlatoTestBamG_generateSideSets_Tri3_UnitTest ... [Passed] (2.3e-05 sec)
24. PlatoTestBamG_generateSideSets_Tri3_2x2_UnitTest ... [Passed] (2e-05 sec)

Total Time: 0.000663 sec

Summary: total = 25, run = 25, passed = 25, failed = 0

End Result: TEST PASSED
<end of output>
Test time =   0.02 sec
----------------------------------------------------------
Test Passed.
"BamG_UnitTester" end time: Oct 31 09:36 MDT
"BamG_UnitTester" time elapsed: 00:00:00
----------------------------------------------------------

End testing: Oct 31 09:36 MDT
